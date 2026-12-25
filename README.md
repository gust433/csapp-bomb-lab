# csapp-bomb-lab

Phase 1: 
ใช้คำสั่งดังนี้
1.gdb ./bomb
2.disassemble phase_1 : จะได้ code assembler ของ phase 1
3.break phase_1
4.break explode_bomb
5.run            :  จากนั้นใส่อะไรก็ได้
6.info registers :  จะได้ข้อมูล register ขณะที่อยู่ phase 1
7.x/s ADDRESS <- ADDRESS ของ rax, rsi, rdi คือ 0x603780 จะได้ค่าที่เรา input ลงไปในครั้งแรก
8.continue แล้วให้ใช้ info registers จะได้ข้อมูลของ explode_bomb
9.จากนั้นใช้ x/s ADDRESS ของ rsi, rdi ของ explode_bomb คือ 0x402400 จะได้รหัส

รหัสคือสตริง "Border relations with Canada have never been better."

Phase 2:

Phase 3:

Phase 4:

Phase 5:

Phase 6:
