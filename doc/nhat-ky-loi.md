# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim): PASS: 206/206 phep nhan dung
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien: LOI t=205000: ket qua thu 1 p=0x00000000, mong doi 0x0000008f
- Tren dang song: phep nhan nao, thoi diem, tin hieu nao khac voi dac ta:Phep nhan 1 (13 x 11, nhan o t = 35 ns). O cnt = 0 (35..45 ns), mplier = 0x000b (mplier[0] = 1) nhung cong b da doi sang 0x0000; tai canh len t = 45 ns (sang cnt = 1), acc van la 0x00000000 thay vi 0x0000000d nhu make trace.
- Vi sao smoke test khong thay: Smoke test giu nguyen a, b suot thoi gian tinh cho den khi nhan xong ket qua, nen b[cnt] luon trung mplier[0].
- Dong RTL sai va cach sua: Dong 57 rtl/mul16.sv viet if (b[cnt]) acc <= acc + mcand; (doc truc tiep cong b), sua thanh if (mplier[0]) acc <= acc + mcand;.

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   | PASS                           |                                          |
| 2   | PASS                           |                                          |
| 3   | FAIL                           |                                          |
| 4   | FAIL                           |                                          |
| 5   | PASS                           |                                          |
Smoke test khong bao gio thu: resp_ready = 0(backpressure), bat req_valid = 1 khi bo nhan dang ban (CALC/DONE), va doi a,b ngay sau canh nhan yeu cau.
## Ban 1

- Dong LOI dau tien:
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4):
- Tren dang song: thoi diem, tin hieu sai, gia tri:
- Gia thuyet (dong RTL nao sai, vi sao):
- Xac nhan:

## Ban 2

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 3

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 4

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 5

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
