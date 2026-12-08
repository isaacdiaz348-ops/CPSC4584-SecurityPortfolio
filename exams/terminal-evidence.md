file MHS-F26-B6Q4Y8J2.zip
MHS-F26-B6Q4Y8J2.zip: Zip archive data, made by v2.0 UNIX, extract using at least v2.0, last modified Dec 07 2026 22:31:54, uncompressed size 0, method=deflate

ls -lh MHS-F26-B6Q4Y8J2.zip
-rw-rw-r-- 1 user user 7.5K Dec  8  2026 MHS-F26-B6Q4Y8J2.zip

unzip -l MHS-F26-B6Q4Y8J2.zip
Archive:  MHS-F26-B6Q4Y8J2.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
        0  2026-12-07 22:31   terminal-evidence.md
      509  2026-12-07 22:31   final-exam.md
     3047  2026-12-07 22:31   START-HERE.md
    15624  2026-12-07 22:31   evidence/monitor.elf
        7  2026-12-07 22:31   evidence/ledger-tip.txt
      192  2026-12-07 22:31   evidence/memory.hex
      227  2026-12-07 22:31   evidence/wallet_history.csv
      202  2026-12-07 22:31   evidence/memory-layout.txt
    15624  2026-12-07 22:31   evidence/pharma.elf
      315  2026-12-07 22:31   evidence/access.log
      259  2026-12-07 22:31   evidence/http.txt
---------                     -------
    36006                     11 files

unzip -t MHS-F26-B6Q4Y8J2.zip
Archive:  MHS-F26-B6Q4Y8J2.zip
    testing: terminal-evidence.md     OK
    testing: final-exam.md            OK
    testing: START-HERE.md            OK
    testing: evidence/monitor.elf     OK
    testing: evidence/ledger-tip.txt   OK
    testing: evidence/memory.hex      OK
    testing: evidence/wallet_history.csv   OK
    testing: evidence/memory-layout.txt   OK
    testing: evidence/pharma.elf      OK
    testing: evidence/access.log      OK
    testing: evidence/http.txt        OK
No errors detected in compressed data of MHS-F26-B6Q4Y8J2.zip.

echo "=== W08 ==="
=== W08 ===
cat evidence/http.txt
GET /portal HTTP/1.1
Host: portal.example.invalid

HTTP/1.1 200 OK
Content-Type: text/html

POST /login HTTP/1.1
Host: portal.example.invalid

HTTP/1.1 302 Found
Location: /portal/b6q4y8j2
Set-Cookie: MHS_B6Q4=d7a38a8f59c4d990978c5fad; HttpOnly; SameSite=Lax

echo "=== W09 ==="
=== W09 ===
cat evidence/access.log
490637 192.0.2.73 GET /appointments?last_name=%27%20UNION%20SELECT%20NULL%2C4059%2CNULL%20-- HTTP/1.1
246755 192.0.2.33 GET /appointments?last_name=Jones%27%20-- HTTP/1.1
596205 192.0.2.254 GET /appointments?last_name=Smith HTTP/1.1
260917 192.0.2.179 GET /appointments?last_name=%27%20OR%20%271%27%3D%271 HTTP/1.1

echo "=== W10 ==="
=== W10 ===
file evidence/monitor.elf
evidence/monitor.elf: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=9233e28b8b9ae631fcb0dfaaced435c11541586b, for GNU/Linux 3.2.0, not stripped

readelf -h evidence/monitor.elf
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              EXEC (Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Version:                           0x1
  Entry point address:               0x401020
  Start of program headers:          64 (bytes into file)
  Start of section headers:          13832 (bytes into file)
  Flags:                             0x0
  Size of this header:               64 (bytes)
  Size of program headers:           56 (bytes)
  Number of program headers:         14
  Size of section headers:           64 (bytes)
  Number of section headers:         28
  Section header string table index: 27

strings evidence/monitor.elf | grep -E "MHS-BIN-|.{5,}"
AXk/lib64/ld-linux-x86-64.so.2
__libc_start_main
libc.so.6
GLIBC_2.34
__gmon_start__
MHS-BIN-fec1ffaea4fb1f09
GCC: (Debian 14.2.0-19) 14.2.0
crt1.o
__abi_tag
crtstuff.c
deregister_tm_clones
__do_global_dtors_aux
completed.0
__do_global_dtors_aux_fini_array_entry
frame_dummy
__frame_dummy_init_array_entry
sample.c
__FRAME_END__
_DYNAMIC
__GNU_EH_FRAME_HDR
_GLOBAL_OFFSET_TABLE_
__libc_start_main@GLIBC_2.34
_edata
_fini
__data_start
__gmon_start__
__dso_handle
_IO_stdin_used
_dl_relocate_static_pie
__bss_start
evidence
__TMC_END__
_init
.symtab
.strtab
.shstrtab
.note.gnu.property
.note.gnu.build-id
.interp
.gnu.hash
.dynsym
.dynstr
.gnu.version
.gnu.version_r
.rela.dyn
.init
.text
.fini
.rodata
.eh_frame_hdr
.eh_frame
.note.ABI-tag
.init_array
.fini_array
.dynamic
.got.plt
.data
.comment

xxd -l 16 evidence/monitor.elf
00000000: 7f45 4c46 0201 0100 0000 0000 0000 0000  .ELF............

sha256sum evidence/monitor.elf
9af9880f4f50039ef6f5d470923790b4d4e050ea38a43da52cc2f290b19c61a8  evidence/monitor.elf

echo "=== W11 ==="
=== W11 ===
cat evidence/memory-layout.txt
Buffer starts at offset 0, capacity 48 bytes. Four saved frame bytes follow buffer. Next four bytes are saved return address, little endian. Remaining bytes are captured evidence. Do not execute bytes.

cat evidence/memory.hex
90 90 90 90 90 90 90 90 90 90 90 90 90 90 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 42 42 42 42 6d 0b eb 18 32 38 38 30 35 31 36 35

echo "=== W12 ==="
=== W12 ===
file evidence/pharma.elf
evidence/pharma.elf: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=cbbbacf0ed4b5d5cc864fe75aa9dfc72a83628f7, for GNU/Linux 3.2.0, not stripped

strings evidence/pharma.elf | grep -E "https://|/tmp/|ENC:|.{5,}"
/lib64/ld-linux-x86-64.so.2
__libc_start_main
libc.so.6
GLIBC_2.34
__gmon_start__
https://node-b6q4y8j2.example.invalid/update
/tmp/.b6q4y8j2.pid
ENC:TUhTLVJFVi0xNDkyNzc3ZDNkN2U3ZDM5
GCC: (Debian 14.2.0-19) 14.2.0
crt1.o
__abi_tag
crtstuff.c
deregister_tm_clones
__do_global_dtors_aux
completed.0
__do_global_dtors_aux_fini_array_entry
frame_dummy
__frame_dummy_init_array_entry
sample.c
__FRAME_END__
_DYNAMIC
__GNU_EH_FRAME_HDR
_GLOBAL_OFFSET_TABLE_
__libc_start_main@GLIBC_2.34
_edata
_fini
__data_start
__gmon_start__
__dso_handle
_IO_stdin_used
_dl_relocate_static_pie
__bss_start
evidence
__TMC_END__
_init
.symtab
.strtab
.shstrtab
.note.gnu.property
.note.gnu.build-id
.interp
.gnu.hash
.dynsym
.dynstr
.gnu.version
.gnu.version_r
.rela.dyn
.init
.text
.fini
.rodata
.eh_frame_hdr
.eh_frame
.note.ABI-tag
.init_array
.fini_array
.dynamic
.got.plt
.data
.comment

xxd -l 16 evidence/pharma.elf
00000000: 7f45 4c46 0201 0100 0000 0000 0000 0000  .ELF............

sha256sum evidence/pharma.elf
4de1ee5a8601e28ef857ed524df1082f582dda6d654a50708258b98b56373fba  evidence/pharma.elf

echo "=== W13 ==="
=== W13 ===
cat evidence/ledger-tip.txt
900300

cat evidence/wallet_history.csv
id,type,amount_sats,height,receipt_ref,fee_sats
RB6Q41,receipt,35574,900290,,0
RB6Q42,receipt,29325,900291,,0
RB6Q43,receipt,24922,900292,,0
TB6Q41,transfer,35270,900295,RB6Q41,304
TB6Q42,transfer,29125,900296,RB6Q42,200

sha256sum evidence/wallet_history.csv
a444d8e52061fe8d7dc31d71b99ce6fe5545802353426392dd97cb6d478d13f9  evidence/wallet_history.csv
