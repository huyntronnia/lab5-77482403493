# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim): PASS: 206/206 phep nhan dung
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien: LOI t=205000: ket qua thu 1 p=0x00000000, mong doi 0x0000008f
- Tren dang song: phep nhan nao, thoi diem, tin hieu nao khac voi dac ta: Phep nhan 1 (13 x 11, nhan o t = 35 ns). O cnt = 0 (35..45 ns), mplier = 0x000b (mplier[0] = 1) nhung cong b da doi sang 0x0000; tai canh len t = 45 ns (sang cnt = 1), acc van la 0x00000000 thay vi 0x0000000d nhu make trace.
- Vi sao smoke test khong thay: Smoke test giu nguyen a, b suot thoi gian tinh cho den khi nhan xong ket qua, nen b[cnt] luon trung mplier[0].
- Dong RTL sai va cach sua: Dong 57 rtl/mul16.sv viet if (b[cnt]) acc <= acc + mcand; (doc truc tiep cong b), sua thanh if (mplier[0]) acc <= acc + mcand;.

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   | PASS                           | FAIL                                     |
| 2   | PASS                           | FAIL                                     |
| 3   | FAIL                           | FAIL                                     |
| 4   | FAIL                           | FAIL                                     |
| 5   | PASS                           | FAIL                                     |

- Smoke test khong bao gio thu: resp_ready = 0 (backpressure), bat req_valid = 1 khi bo nhan dang ban (CALC/DONE), va doi a, b ngay sau canh nhan yeu cau.

## Ban 1

- Dong LOI dau tien: LOI A1 t=1475000: dang bi giu ma resp_valid=0, p=0x00000000 (canh truoc p=0x00000000)
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4): A1
- Tren dang song: thoi diem, tin hieu sai, gia tri: Tai t = 1455 ns mach vao DONE (state = 2, resp_valid = 1, p = 0x00000000). Khi gap backpressure (resp_ready = 0), tai canh len t = 1465 ns FSM khong giu o DONE ma tu chuyen ve IDLE (state = 0, resp_valid = 0), nen canh t = 1475 ns bi A1 bat loi.
- Gia thuyet (dong RTL nao sai, vi sao): Nhanh DONE trong always_comb cua FSM chuyen thang sang IDLE ma khong kiem tra dieu kien if (resp_ready).
- Xac nhan: Dong 44 cua rtl_loi/mul16_l1.sv viet `DONE: state_next = IDLE;` (thieu `if (resp_ready)`).

## Ban 2

- Dong LOI dau tien: LOI A2 t=205000: req_ready va resp_valid cung bang 1
- Kiem tra nao bat duoc: A2
- Tren dang song: Sau canh len t = 195 ns phep nhan 1 vao DONE (state = 2, resp_valid = 1), nhung req_ready cung bang 1 cung luc voi resp_valid = 1, nen tai canh len t = 205 ns bi A2 bat loi.
- Gia thuyet: Dong assign req_ready gan sai dieu kien trang thai (bat req_ready = 1 ca khi state == DONE).
- Xac nhan: Dong 65 cua rtl_loi/mul16_l2.sv viet `assign req_ready = (state != CALC);` thay vi `assign req_ready = (state == IDLE);`.

## Ban 3

- Dong LOI dau tien: LOI A3 t=195000: do tre 15 chu ky, dac ta la 16
- Kiem tra nao bat duoc: A3
- Tren dang song: Phep nhan 1 nhan yeu cau o t = 35 ns. Khi cnt moi dem den 14 (175..185 ns), tai canh len t = 185 ns FSM da chuyen som sang DONE (resp_valid = 1 sau 15 chu ky thay vi 16 chu ky), bo sot vong cnt = 15 (bit b[15]).
- Gia thuyet: Hang so LAST hoac dieu kien roi CALC so sanh cnt voi W - 2 thay vi W - 1.
- Xac nhan: Dong 23 cua rtl_loi/mul16_l3.sv khai bao `localparam int LAST = W - 2;` thay vi `W - 1`.

## Ban 4

- Dong LOI dau tien: LOI t=385000: ket qua thu 2 p=0x0000008f, mong doi 0x00000000
- Kiem tra nao bat duoc: scoreboard
- Tren dang song: Phep nhan 1 (13 x 11) ket thuc voi acc = 0x0000008f. Tai canh len t = 215 ns nhan phep nhan 2 (0 x 0), state sang CALC nhung acc khong xoa ve 0 ma van giu 0x0000008f den DONE (t = 375 ns), tra ra p = 0x0000008f o t = 385 ns.
- Gia thuyet: Nhanh nap datapath `if (state == IDLE && req_valid)` thieu lenh xoa `acc <= '0;`.
- Xac nhan: Trong khoi `if (state == IDLE && req_valid)` (dong 51-54 cua rtl_loi/mul16_l4.sv) bi thieu dong `acc <= '0;`.

## Ban 5

- Dong LOI dau tien: LOI A1 t=3845000: dang bi giu ma resp_valid=1, p=0x00000000 (canh truoc p=0x599f047b)
- Kiem tra nao bat duoc: A1 (va scoreboard)
- Tren dang song: Tai t = 3825 ns phep nhan 21 vao DONE (state = 2, resp_valid = 1, p = 0x599f047b) nhung bi backpressure (resp_ready = 0) trong khi driver dang bat req_valid = 1 cho phep ke tiep. Tai canh len t = 3835 ns (van o DONE), acc va p bi xoa ve 0x00000000.
- Gia thuyet: Dieu kien nap datapath cho phep nap ca khi state == DONE (vi du viet `state != CALC && req_valid` thay vi `state == IDLE && req_valid`).
- Xac nhan: Dong 51 cua rtl_loi/mul16_l5.sv viet `if (state != CALC && req_valid) begin` thay vi `if (state == IDLE && req_valid) begin`.

Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
