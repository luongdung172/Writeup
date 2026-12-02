# VuVT forensics challenge
---
## Scenario
I did not remember it correctly, but something like VuVT downloaded an "update.exe" from the Internet which cause data encryption. Decrypt them to restore the original data.

## Provided artifacts

```
luongdung@lngdun:/mnt/e/CSCV2026/VuVT$ file *
LocaleMetaData: directory
Users:          directory
mem.raw:        data
network.pcapng: pcapng capture file - version 1.0
sysmon.evtx:    MS Windows Vista-8.1 Event Log, 82 chunks (no. 81 in use), next record no. 3630
```

There is one Sysmon's log file, one memory dump at that time, one packet capture, a folder in `C:/Users` directory of the compromise system.

## Initial investigation

### Memory dump

At first, I analyzed the memory dump, and got some basic information such as Windows version, dump time, kernal base address.

```
luongdung@lngdun:/mnt/e/CSCV2026/VuVT$ vol -f mem.raw windows.info
Volatility 3 Framework 2.27.0
Progress:  100.00               PDB scanning finished
Variable        Value

Kernel Base     0xf80286c06000
DTB     0x1aa000
Symbols file:///home/luongdung/.local/share/pipx/venvs/volatility3/lib/python3.12/site-packages/volatility3/symbols/windows/ntkrnlmp.pdb/039281E5F80D4711858194C121C9D89D-1.json.xz
Is64Bit True
IsPAE   False
layer_name      0 WindowsIntel32e
memory_layer    1 FileLayer
KdVersionBlock  0xf80286fafd50
Major/Minor     15.17134
MachineType     34404
KeNumberProcessors      1
SystemTime      2026-08-25 04:37:22+00:00
NtSystemRoot    C:\Windows
NtProductType   NtProductWinNt
NtMajorVersion  10
NtMinorVersion  0
PE MajorOperatingSystemVersion  10
PE MinorOperatingSystemVersion  0
PE Machine      34404
PE TimeDateStamp        Wed Apr 11 04:04:54 2018
```

I continued to check for running processes, and there are two malicious entries relating to `update.exe` and `updater.exe` which were mentioned in the scenario.

![alt text](image.png)

They were both spawned by the same Parent process which is `explorer.exe`.

### Sysmon's log

But to ensure which one really cause data encryption, I changed to analyze Sysmon's log. I parsed those events in that `.evtx` file using `EvtxECmd.exe` to turn them into `.csv` format, then filter for the keyword `update` in `TimelineExplorer`.

![alt text](image-1.png)

All encrypted files was in the same folder.

```
luongdung@lngdun:/mnt/e/CSCV2026/VuVT/Users/Public/MetaData/Data$ ls
1337dakl.txt.enc  7z2409-x64.exe.enc  IMG_4287.jpeg.enc  IMG_4288.jpeg.enc  flag.jpeg.enc  hi.txt.enc  ptit.txt.enc
```

The encryption was caused by `update.exe`.

### Packet capture

![alt text](image-2.png)

Pivotted to the packet capture, in Conversation Statistics, there was a significant number of packets transferring from `192.168.56.10` to `192.168.56.1`, so my guess was that `192.168.56.10` was the victim's IPv4 address, and `192.168.56.1` was the attacker.

![alt text](image-3.png)

In TCP Stream 2, `update.exe` sent a request to endpoint `/api/check` and received the campaign ID `X7A91C`.

## Reverse executable

Now I have known `update.exe` caused data encryption on this machine, I used IDA to reverse this binary to understand its mechanism in order to decrypt those 7 encrypted files.

In main function, this binary created a string of the endpoint which I have mentioned in pcap file then called for `sub_406500()` function.

![alt text](image-4.png)

### sub_406500()

![alt text](image-5.png)

In short, it calls for functions such as WinHttpOpen(), WinHttpConnect(), WinHttpOpenRequest(),... mainly to connect to server and establish C2 port. And the response from server will be saved into `Buf`.

### sub_406940()

![alt text](image-6.png)

This function is where the response from server being handle.

![alt text](image-7.png)

It extracts `campaign` variable in the response from server, this is what I have saw in packet capture earlier, the string was `X7A91C`.

### Key generation

<details>
<summary>Upcoming code in main function</summary>

```c
  if ( v5 != v7 )
  {
    v8 = v7;
    do
    {
      *(_BYTE *)v5 = tolower(*(unsigned __int8 *)v5);
      v5 = (void **)((char *)v5 + 1);
    }
    while ( v5 != v8 );
    CurrentProcessId = (DWORD)phAlgorithm;
    v79 = v98;
    phHash = v97;
    v78 = (void **)v96[0];
  }
  v9 = v101;
  do
  {
    --v9;
    v10 = 4 * (CurrentProcessId / 0xA);
    CurrentProcessId /= 0xAu;
    *v9 = (_BYTE)phAlgorithm - 2 * (v10 + CurrentProcessId) + 48;
    phAlgorithm = (BCRYPT_ALG_HANDLE)CurrentProcessId;
  }
  while ( CurrentProcessId );
  Src = v9;
  v64[0] = 0;
  v11 = v9 == v101;
  v12 = (char *)phHash;
  v65 = 0;
  v66 = 15;
  if ( !v11 )
    sub_408070(v64, Src, v101 - (_BYTE *)Src);
  LOBYTE(v103) = 6;
  if ( v12 == (char *)0x7FFFFFFF )
LABEL_122:
    sub_4011F0();
  v13 = v96;
  v14 = (unsigned int)(v12 + 1);
  v72[0] = 0;
  if ( v79 >= 0x10 )
    v13 = v78;
  v15 = 15;
  Src = v13;
  v16 = v72;
  v73 = 0;
  v74 = 0;
  phAlgorithm = v72;
  if ( v14 > 0xF )
  {
    v15 = v14 | 0xF;
    if ( (v14 | 0xF) <= 0x7FFFFFFF )
    {
      if ( v15 < 0x16 )
        v15 = 22;
    }
    else
    {
      v15 = 0x7FFFFFFF;
    }
    v17 = __CFADD__(v15, 1) ? -1 : v15 + 1;
    if ( v17 < 0x1000 )
    {
      if ( v17 )
      {
        v16 = (void **)operator new(__CFADD__(v15, 1) ? -1 : v15 + 1);
        v14 = (unsigned int)(v12 + 1);
      }
      else
      {
        v16 = 0;
      }
    }
    else
    {
      if ( v17 + 35 < v17 )
        sub_401150();
      v18 = operator new(v17 + 35);
      v19 = v18;
      if ( !v18 )
        goto LABEL_124;
      v16 = (void **)(((unsigned int)v18 + 35) & 0xFFFFFFE0);
      v14 = (unsigned int)(v12 + 1);
      *(v16 - 1) = v19;
    }
    phAlgorithm = v16;
    v72[0] = v16;
  }
  v73 = v14;
  v74 = v15;
  memmove(v16, Src, (size_t)v12);
  *(_WORD *)&v12[(_DWORD)phAlgorithm] = 124;
  LOBYTE(v103) = 7;
  sub_4095C0((int)Src, v72, v64);
  LOBYTE(v103) = 8;
  v20 = v76;
  if ( v77 == v76 )
  {
    LOBYTE(Src) = 0;
    v22 = (void **)sub_409210(v75, 1, (int)Src, (int)L"|", 1u);
  }
  else
  {
    ++v76;
    v21 = v75;
    if ( v77 >= 0x10 )
      v21 = (void **)v75[0];
    *(_WORD *)((char *)v21 + v20) = 124;
    v22 = v75;
  }
  v67[0] = 0;
  v68 = 0;
  *(_OWORD *)v67 = *(_OWORD *)v22;
  v68 = *((_QWORD *)v22 + 2);
  v22[4] = 0;
  v22[5] = (void *)15;
  *(_BYTE *)v22 = 0;
  LOBYTE(v103) = 9;
  v23 = sub_407B80(v67, v93);
  pbInput[0] = 0;
  cbInput[0] = 0;
  cbInput[1] = 0;
  *(_OWORD *)pbInput = *(_OWORD *)v23;
  *(_QWORD *)cbInput = *(_QWORD *)(v23 + 16);
  *(_DWORD *)(v23 + 16) = 0;
  *(_DWORD *)(v23 + 20) = 15;
  *(_BYTE *)v23 = 0;
  LOBYTE(v103) = 11;
  if ( HIDWORD(v68) >= 0x10 )
  {
    v24 = v67[0];
    if ( (unsigned int)(HIDWORD(v68) + 1) >= 0x1000 )
    {
      v24 = (void *)*((_DWORD *)v67[0] - 1);
      if ( (unsigned int)((char *)v67[0] - (char *)v24 - 4) > 0x1F )
        goto LABEL_124;
    }
    sub_40AA25(v24);
  }
  v68 = 0xF00000000LL;
  LOBYTE(v67[0]) = 0;
  LOBYTE(v103) = 12;
  if ( v77 >= 0x10 )
  {
    v25 = v75[0];
    if ( v77 + 1 >= 0x1000 )
    {
      v25 = (void *)*((_DWORD *)v75[0] - 1);
      if ( (unsigned int)((char *)v75[0] - (char *)v25 - 4) > 0x1F )
        goto LABEL_124;
    }
    sub_40AA25(v25);
  }
  v76 = 0;
  v77 = 15;
  LOBYTE(v75[0]) = 0;
  LOBYTE(v103) = 13;
  if ( v74 >= 0x10 )
  {
    v26 = v72[0];
    if ( v74 + 1 >= 0x1000 )
    {
      v26 = (void *)*((_DWORD *)v72[0] - 1);
      if ( (unsigned int)((char *)v72[0] - (char *)v26 - 4) > 0x1F )
        goto LABEL_124;
    }
    sub_40AA25(v26);
  }
  v73 = 0;
  v74 = 15;
  LOBYTE(v72[0]) = 0;
  LOBYTE(v103) = 14;
  if ( v66 < 0x10 )
    goto LABEL_56;
  v27 = v64[0];
  if ( v66 + 1 >= 0x1000 )
  {
    v27 = (void *)*((_DWORD *)v64[0] - 1);
    if ( (unsigned int)((char *)v64[0] - (char *)v27 - 4) > 0x1F )
LABEL_124:
      _invalid_parameter_noinfo_noreturn();
  }
  sub_40AA25(v27);
LABEL_56:
  v65 = 0;
  v66 = 15;
  LOBYTE(v64[0]) = 0;
  phAlgorithm = 0;
  phHash = 0;
  if ( BCryptOpenAlgorithmProvider(&phAlgorithm, L"SHA256", 0, 0) )
  {
    _loaddll((char *)1);
    goto LABEL_126;
  }
    v28 = BCryptCreateHash(phAlgorithm, &phHash, 0, 0, 0, 0, 0);
  v54 = 0;
  if ( v28 )
  {
LABEL_126:
    BCryptCloseAlgorithmProvider(phAlgorithm, v54);
    _loaddll((char *)1);
LABEL_127:
    v55 = phHash;
    goto LABEL_128;
  }
  v29 = (UCHAR *)pbInput;
  if ( cbInput[1] >= 0x10 )
    v29 = pbInput[0];
  if ( BCryptHashData(phHash, v29, cbInput[0], 0) )
    goto LABEL_127;
  *(_OWORD *)pbOutput = 0;
  v63 = 0;
  v30 = BCryptFinishHash(phHash, pbOutput, 0x20u, 0);
```

</details>

It takes the computer name, lowercase it, `update.exe` PID, and campaign string, join together with `|`. Finally, calculate its SHA256 dump and takes it as the AES key used for encryption.

### sub_405F20()

This function decided which directory does this encryption targeted.

![alt text](image-8.png)

![alt text](image-9.png)

It is `C:\\Users\\Public\\MetaData\\Data` as expected in Sysmon's log.

### sub_405C90()

Also inslide `sub_405F20()`, it calls for `sub_405C90()`. From the output string (if encryption failed), I guess this function is used for encrypting every single files.

![alt text](image-10.png)

Since this function is kinda important so I'm gonna paste it all here.

<details>
<summary>sub_405C90()</summary>

```c
char __fastcall sub_405C90(_DWORD *lpFileName, int a2)
{
  int v2; // esi
  void **v4; // edx
  int v5; // ecx
  int v6; // ebx
  void **v7; // esi
  void *v8; // ecx
  int v9; // ecx
  int *v10; // eax
  void **v11; // eax
  char v12; // bl
  int v13; // ecx
  int *v14; // eax
  const WCHAR *v15; // eax
  int v16; // ecx
  void **v17; // esi
  FILE *v18; // eax
  void *v19; // ecx
  void *v20; // ecx
  UCHAR pbBuffer[8]; // [esp+10h] [ebp-60h] BYREF
  int v23; // [esp+18h] [ebp-58h]
  void *Src[4]; // [esp+1Ch] [ebp-54h] BYREF
  int v25; // [esp+2Ch] [ebp-44h]
  unsigned int v26; // [esp+30h] [ebp-40h]
  int v27; // [esp+34h] [ebp-3Ch]
  int v28; // [esp+38h] [ebp-38h]
  int v29[2]; // [esp+3Ch] [ebp-34h] BYREF
  int v30; // [esp+44h] [ebp-2Ch]
  void *Block[4]; // [esp+48h] [ebp-28h] BYREF
  int v32; // [esp+58h] [ebp-18h]
  unsigned int v33; // [esp+5Ch] [ebp-14h]
  int v34; // [esp+6Ch] [ebp-4h]

  v2 = a2;
  v27 = a2;
  v23 = 0;
  *(_QWORD *)pbBuffer = 0;
  if ( BCryptGenRandom(0, pbBuffer, 0xCu, 2u) )
  {
    _loaddll((char *)1);
    goto LABEL_37;
  }
  *(_QWORD *)v29 = *(_QWORD *)pbBuffer;
  v30 = v23;
  sub_4028B0(lpFileName);
  LOBYTE(v28) = 0;
  v34 = 0;
  sub_409A20(v28);
  LOBYTE(v34) = 1;
  v4 = Src;
  v5 = v32;
  if ( v26 >= 8 )
    v4 = (void **)Src[0];
  v6 = v25;
  v28 = v32;
  if ( v25 > v33 - v32 )
  {
    LOBYTE(v27) = 0;
    sub_408F50(Block, v25, v27, (int)v4, v25);
  }
  else
  {
    v7 = Block;
    v32 += v25;
    if ( v33 >= 8 )
      v7 = (void **)Block[0];
    memmove((char *)v7 + 2 * v5, v4, 2 * v25);
    *((_WORD *)v7 + v6 + v28) = 0;
    v2 = v27;
  }
  LOBYTE(v34) = 0;
  if ( v26 >= 8 )
  {
    v8 = Src[0];
    if ( 2 * v26 + 2 < 0x1000
      || (v8 = (void *)*((_DWORD *)Src[0] - 1), (unsigned int)((char *)Src[0] - (char *)v8 - 4) <= 0x1F) )
    {
      sub_40AA25(v8);
      goto LABEL_13;
    }
LABEL_37:
    _invalid_parameter_noinfo_noreturn();
  }
LABEL_13:
  v25 = 0;
  LOWORD(Src[0]) = 0;
  v26 = 7;
  if ( (unsigned __int8)sub_404FA0((LPCWSTR)lpFileName, v2, (int)v29) )
  {
    sub_404F00(lpFileName, v29);
    v13 = 12;
    v14 = v29;
    do
    {
      *(_BYTE *)v14 = 0;
      v14 = (int *)((char *)v14 + 1);
      --v13;
    }
    while ( v13 );
    v15 = (const WCHAR *)lpFileName;
    if ( lpFileName[5] >= 8u )
      v15 = (const WCHAR *)*lpFileName;
    if ( !(unsigned __int8)__std_fs_remove(v15) )
    {
      sub_4082B0((LPCWCH)lpFileName, (LPSTR)Src, v16);
      v17 = Src;
      if ( v26 >= 0x10 )
        v17 = (void **)Src[0];
      v18 = __acrt_iob_func(2u);
      sub_401020(v18, "[-] Warning: Failed to delete original file: %s\n", (const char *)v17);
      if ( v26 >= 0x10 )
      {
        v19 = Src[0];
        if ( v26 + 1 >= 0x1000 )
        {
          v19 = (void *)*((_DWORD *)Src[0] - 1);
          if ( (unsigned int)((char *)Src[0] - (char *)v19 - 4) > 0x1F )
            _invalid_parameter_noinfo_noreturn();
        }
        sub_40AA25(v19);
      }
    }
    v12 = 1;
  }
  else
  {
    v9 = 12;
    v10 = v29;
    do
    {
      *(_BYTE *)v10 = 0;
      v10 = (int *)((char *)v10 + 1);
      --v9;
    }
    while ( v9 );
    v11 = Block;
    if ( v33 >= 8 )
      v11 = (void **)Block[0];
    __std_fs_remove((LPCWSTR)v11);
    v12 = 0;
  }
  if ( v33 >= 8 )
  {
    v20 = Block[0];
    if ( 2 * v33 + 2 >= 0x1000 )
    {
      v20 = (void *)*((_DWORD *)Block[0] - 1);
      if ( (unsigned int)((char *)Block[0] - (char *)v20 - 4) > 0x1F )
        _invalid_parameter_noinfo_noreturn();
    }
    sub_40AA25(v20);
  }
  return v12;
}
```
</details>

First, it generates 12 bytes nonce, build the output path having `.enc` on their name, and calls for `sub_404FA0()` for AES_GCM encryption. If success, it saves the nonce via `sub_404F00`, zero the local nonce and delete the original file, delete the partial `.enc` file if failed.


### sub_404FA0()

![alt text](image-11.png)

Files are encrypted using AES256_GCM. 

### sub_404F00()

So the last thing we need is nonce, in `sub_5C90()`, if encryption success, it calls for sub_404F00() to copy the 12-byte nonce into a 24-byte record stored in a global memory buffer/vector.

![alt text](image-12.png)

Which means it is stored persistently in process memory, and we can easily get it from the memory dump that the author gave us.

## Decryption

First, I take the Sha256 of `computer_name|PID|campaign` to get the AES key used for encryption. `computer_name` in Sysmon's log, `PID` in memory dump, and `campaign` in packet capture.

```
luongdung@lngdun:/mnt/e/CSCV2026/VuVT$ printf %s 'desktop-7nnknik|2844|X7A91C' | sha256sum
3c0249e672188f75d3f6a845d534ecfc1bdd2c7c681562393f636d24d4409830  -
```

Now for the nonce in memory dump

```
luongdung@lngdun:/mnt/e/CSCV2026/VuVT$ vol -f mem.raw windows.dlllist --pid 2844 | grep -i update
2844ressupdate.exe      0xfb0000        0x2d000 update.exe      C:\Users\bkav\Downloads\UpdateX7A91C\update.exe -1     2026-08-25 04:35:05.000000 UTC   Disabled
2844    update.exe      0x7ff9eec00000  0x1e1000        ntdll.dll       C:\Windows\SYSTEM32\ntdll.dll   -1      2026-08-25 04:35:05.000000 UTC  Disabled
2844    update.exe      0x77390000      0x52000 wow64.dll       C:\Windows\System32\wow64.dll   -1      2026-08-25 04:35:05.000000 UTC  Disabled
2844    update.exe      0x773f0000      0x78000 wow64win.dll    C:\Windows\System32\wow64win.dll        6       2026-08-25 04:35:05.000000 UTC  Disabled
2844    update.exe      0x77470000      0xa000  wow64cpu.dll    C:\Windows\System32\wow64cpu.dll        6       2026-08-25 04:35:05.000000 UTC  Disabled
2844    update.exe      0xfb0000        0x2d000 update.exe      C:\Users\bkav\Downloads\UpdateX7A91C\update.exe -      1676-10-25 20:40:16.000000 UTC   Disabled
```

```
luongdung@lngdun:/mnt/e/CSCV2026/VuVT$ vol -f mem.raw windows.memmap --pid 2844 | grep -i fd9
0xfd9000        0x19138000      0x1000  0x10a000        Disabled
```

```
luongdung@lngdun:/mnt/e/CSCV2026/VuVT$ xxd -e -g4 -s 0x10a568 -l 12 pid.2844.dmp
0010a568: 00d84d20 00d84dc8 00d85920             M...M.. Y..
```

```
luongdung@lngdun:/mnt/e/CSCV2026/VuVT$ vol -f mem.raw windows.memmap --pid 2844 | grep -i "0xd84000"
0xd84000        0x45322000      0x1000  0xe2000 Disabled
```

Using the relocated image base (0xFB0000), the global nonce-record vector was located at 0xFD9568; its begin and current pointers (0xD84D20–0xD84DC8) showed that it contained seven 24-byte records. Mapping 0xD84D20 through windows.memmap to offset 0xE2D20 in the process dump allowed the records to be extracted, where bytes 8–19 of each record are the 12-byte AES-GCM nonce.

![alt text](image-13.png)

Now we can decrypt all 7 encrypted files and get the flag.

![alt text](image-14.png)

---
FLAG: **CSCV2026{c0rr3l4t3_b3f0r3_d3crypt}**
---

Reverse-engineering is kinda heavy in this forensics challenge btw.