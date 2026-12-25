# csapp-bomb-lab

Phase 1: 
ใช้คำสั่งดังนี้
1. gdb ./bomb
2. disassemble phase_1 : จะได้ code assembler ของ phase 1
3. break phase_1
4. break explode_bomb
5. run            :  จากนั้นใส่อะไรก็ได้
6. info registers :  จะได้ข้อมูล register ขณะที่อยู่ phase 1
7. x/s ADDRESS <- ADDRESS ของ rax, rsi, rdi คือ 0x603780 จะได้ค่าที่เรา input ลงไปในครั้งแรก
8. continue แล้วให้ใช้ info registers จะได้ข้อมูลของ explode_bomb
9. จากนั้นใช้ x/s ADDRESS ของ rsi, rdi ของ explode_bomb คือ 0x402400 จะได้รหัส

รหัสคือสตริง "Border relations with Canada have never been better."

Phase 2:
ใช้คำสั่งดังนี้
1. gdb ./bomb
2. disassemble phase_2 : จะได้พบกับ instruction
3. สามารถเช็คตัวรับ input ได้จากการ break read_six_numbers จากนั้นใช้ info registers หา __isoc99_sscanf@plt เพื่อ break แล้ว run
4. เมื่อ break แล้วลอง x/s ADDRESS ของ rsi จะพบกับ "%d %d %d %d %d %d" ก็คือวิธีใส่เลขรหัส
5. สังเกตจาก disas ของ phase 2 จะพบว่ามีการ loop หลังจาก read_six_numbers โดยเริ่มนับที่ 0x1 หรือ 1
6. จากนั้นจะ je ถ้าเลขตรงไม่งั้นจะระเบิด ไปที่ <phase_2+52> ก็คือ rbx ชี้ตัวที่ 2 จากนั้น rbp ชี้ตำแหน่งถัดจากตัวที่ 6 (จุดจบ)
7. jmp ไปที่ <phase_2+27> จะพบกับ -0x4 หรือ eax ตัวก่อนหน้า จากนั้นนำ eax + eax จะได้ eax ตัวถัดไป จากนั้น je ไป <phase_2+41>
8. ไปตัวถัดไป $0x4,%rbx และ loop ที่ <phase_2+27> ก็คือจะเลื่อนไปตัวถัดไปจนกว่าจะครบ 6 ตัว

รหัสคือเลข 1 2 4 8 16 32

Phase 3:
ใช้คำสั่งดังนี้
1. gdb ./bomb
2. disassemble phase_3 : จะได้พบกับ instruction phase_3 explode_bomb
3. สามารถเช็คตัวรับ input ได้จากการใช้ info registers หา __isoc99_sscanf@plt เพื่อ break แล้ว run
4. เมื่อ break แล้วลอง x/s ADDRESS ของ rsi จะพบกับ "%d %d" ก็คือวิธีใส่เลขรหัส 2 ตัว
5. สังเกตจาก disas ของ phase 3 จะพบว่ามีการใส่เลขตัวแรกไว้แล้วก็คือ 0 จาก mov    $0x0,%eax
6. จากนั้นจะ jg ไปที่ <phase_3+39> เพราะ 0x1 มากกว่า 0x0
7. สังเกตจาก ja     0x400fad <phase_3+106> จะกระโดดไปหาระเบิด แสดงว่าค่าแรกต้องไม่มากกว่า 7 จากการ cmpl   $0x7,0x8(%rsp)
8. ไปตัวเลขถัดไป mov    0x8(%rsp),%eax จะพบว่า jmp ไปตัว table ที่ 1 เริ่มนับจาก 0
9. จาก mov    $0xcf,%eax จะสามารถแปลงเลขโดย print 0xcf จะได้เลข 207 มา

รหัสคือเลข 0 207

Phase 4: 
ใช้คำสั่งดังนี้
1. gdb ./bomb
2. disassemble phase_4 : จะได้พบกับ instruction phase_4 explode_bomb func4
3. สามารถเช็คตัวรับ input ได้จากการใช้ info registers หา __isoc99_sscanf@plt เพื่อ break แล้ว run
4. เมื่อ break แล้วลอง x/s ADDRESS ของ rsi จะพบกับ "%d %d" ก็คือวิธีใส่เลขรหัส 2 ตัว
5. สังเกตจาก disas ของ phase 4 จะพบว่ามีการเข้าฟังก์ชันพร้อมตัวเลขที่บอกว่า cmpl   $0xe,0x8(%rsp) ไม่เกิน 14 ที่ jbe    0x40103a <phase_4+46>
6. จากนั้นจะพบว่ามีการเตรียมเลข edx, esi, edi โดยเราทราบว่า edx = 14 และ esi = 0 และ edi คือค่าตัวแรก เข้าไปใน func4
7. ภายใน func4 จะพบกับ function หาร 2 จาก shr/add/sar
8. ใน func4 จะคำนวณค่ากลาง mid = lo + (hi - lo) / 2 แล้วเทียบกับตัวเลขตัวแรก (x) ลักษณะเป็น binary search แบบ recursive
ถ้า mid > x จะค้นครึ่งซ้าย (hi = mid - 1) แล้ว return 2 * ผลลัพธ์
ถ้า mid < x จะค้นครึ่งขวา (lo = mid + 1) แล้ว return 2 * ผลลัพธ์ + 1
ถ้า mid == x จะ return 0
9. เมื่อกลับมาที่ phase_4 จะมีการตรวจ test %eax,%eax ถ้าค่าที่ return มาไม่เป็น 0 จะเรียก explode_bomb ดังนั้นต้องเลือกตัวแรกที่ไม่ทำให้ค้นครึ่งขวาเลย ได้แก่ 0, 1, 3, 7
10. จากนั้นตรวจตัวที่สองด้วย cmpl $0x0,0xc(%rsp) จึงต้องใส่ตัวที่สองเป็น 0

รหัสคือ 7 0

Phase 5:
ใช้คำสั่งดังนี้
1. gdb ./bomb
2. break explode_bomb และ break phase_5 เพื่อกันระเบิดและหยุดที่ phase 5
3. disassemble phase_5 จะพบ string_length, strings_not_equal และ explode_bomb
4. สังเกต call string_length ตามด้วย cmp $0x6,%eax แปลว่าต้องใส่ตัวอักษร 6 ตัว
5. ใน loop มี movzbl และ and $0xf,%edx คือหยิบทีละตัวอักษร แล้วเก็บเฉพาะ 4 bit ล่าง (0–15)
6. ค่าที่ได้ถูกใช้เป็น index ในคำสั่ง movzbl 0x4024b0(%rdx),%edx เมื่อใช้ x/s 0x4024b0 จะพบตาราง ซึ่ง 16 ตัวแรกคือ maduiersnfotvbyl
7. ก่อน call strings_not_equal มี mov $0x40245e,%esi เมื่อใช้ x/s 0x40245e จะพบคำเป้าหมาย "flyers"
8. หา index ของแต่ละตัวในตาราง แล้วเลือกตัวอักษรที่ 4 bit ล่างตรงกับ index นั้น

รหัสคือสตริง "ionefg"

Phase 6:
ใช้คำสั่งดังนี้
1. gdb ./bomb
2. break explode_bomb และ break phase_6 เพื่อกันระเบิดและหยุดที่ phase 6
3. disassemble phase_6 จะพบ read_six_numbers, explode_bomb และ loop หลายช่วง
4. call read_six_numbers แปลว่าต้องใส่ตัวเลข 6 ตัว
5. loop ช่วงแรกตรวจว่าทุกตัวอยู่ในช่วง 1–6 และห้ามซ้ำกัน
6. จากนั้นมี mov $0x7,%ecx และ sub คือแปลงแต่ละตัวเป็น 7-x
7. เจอ address 0x6032d0 เมื่อใช้ x/24wx 0x6032d0 จะพบ linked list 6 node
8. โปรแกรมต่อ next ของ node ใหม่ตามลำดับเลขที่แปลงแล้ว
9. loop สุดท้ายใช้ cmp %eax,(%rbx) และ jge ตรวจว่าค่าต้องเรียงจากมากไปน้อย
10. เรียงหมายเลข node ตามค่าได้ 3 4 5 6 1 2
11. แปลงกลับด้วย 7 - x จะได้รหัส

รหัสคือเลข 4 3 2 1 6 5
