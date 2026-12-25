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
ใช้คำสั่งดังนี้
1.gdb ./bomb
2.disassemble phase_2 : จะได้พบกับ instruction
3.สามารถเช็คตัวรับ input ได้จากการ break read_six_numbers จากนั้นใช้ info registers หา __isoc99_sscanf@plt เพื่อ break
4.เมื่อ break แล้วลอง x/s ADDRESS ของ rsi จะพบกับ "%d %d %d %d %d %d" ก็คือวิธีใส่เลขรหัส
5.สังเกตจาก disas ของ phase 2 จะพบว่ามีการ loop หลังจาก read_six_numbers โดยเริ่มนับที่ 0x1 หรือ 1
6.จากนั้นจะ je ถ้าเลขตรงไม่งั้นจะระเบิด ไปที่ <phase_2+52> ก็คือ rbx ชี้ตัวที่ 2 จากนั้น rbp ชี้ตำแหน่งถัดจากตัวที่ 6 (จุดจบ)
7.jmp ไปที่ <phase_2+27> จะพบกับ -0x4 หรือ eax ตัวก่อนหน้า จากนั้นนำ eax + eax จะได้ eax ตัวถัดไป จากนั้น je ไป <phase_2+41>
8.ไปตัวถัดไป $0x4,%rbx และ loop ที่ <phase_2+27> ก็คือจะเลื่อนไปตัวถัดไปจนกว่าจะครบ 6 ตัว

รหัสคือเลข 1 2 4 8 16 32

Phase 3:

ใช้คำสั่งดังนี้
1.gdb ./bomb
2.disassemble phase_3 : จะได้พบกับ instruction
3.สามารถเช็คตัวรับ input ได้จากการใช้ info registers หา __isoc99_sscanf@plt เพื่อ break
4.เมื่อ break แล้วลอง x/s ADDRESS ของ rsi จะพบกับ "%d %d" ก็คือวิธีใส่เลขรหัส 2 ตัว
5.สังเกตจาก disas ของ phase 3 จะพบว่ามีการใส่เลขตัวแรกไว้แล้วก็คือ 0 จาก mov    $0x0,%eax
6.จากนั้นจะ jg ไปที่ <phase_3+39> เพราะ 0x1 มากกว่า 0x0
7.สังเกตจาก ja     0x400fad <phase_3+106> จะกระโดดไปหาระเบิด แสดงว่าค่าแรกต้องไม่มากกว่า 7 จากการ cmpl   $0x7,0x8(%rsp)
8.ไปตัวเลขถัดไป mov    0x8(%rsp),%eax จะพบว่า jmp ไปตัว table ที่ 1 เริ่มนับจาก 0
9.จาก mov    $0xcf,%eax จะสามารถแปลงเลขโดย print 0xcf จะได้เลข 207 มา

รหัสคือเลข 0 207

Phase 4:

Phase 5:

Phase 6:
