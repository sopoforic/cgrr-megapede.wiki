# Megapede v1.3c by Cheesy Software RD File Format #

MEGAPEDE.RD describes the files contained in MEGAPEDE.RES. It is written in
human-readable ASCII, as a sequence of lines separated by CRLF (0x0D0A). Each
line represents a single file.

Each line consists of three parts, each part separated from the others by a
single space (0x20). The first part is the length of the file, the second is
the offset of the beginning of the file, and the third is the file name. Both
the numbers and the file name are encoded in ASCII (i.e. the file length 21466
is encoded by five bytes).

Sample entry:

45673 0 REGISTER.DIG

Which is encoded in hexadecimal as:

34 35 36 37 33 20 30 20 52 45 47 49 53 54 45 52 2E 44 49 47 0D 0A
