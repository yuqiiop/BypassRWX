run:
	@nasm -f bin shellcode.asm -o shellcode.bin
	@python -c "print(''.join(f'0x{b:02x},' for b in open('shellcode.bin','rb').read()))"