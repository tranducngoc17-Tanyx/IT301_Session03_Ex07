# Phân tích lỗi: số dư tiết kiệm online

## 1. Chạy tay balance_after(10000000, 6, 3)

| Tầng (years) | Giá trị trả về | Lãi được tính trên |
|---|---:|---:|
| 1 | 10.600.000 | 10.000.000 |
| 2 | 11.200.000 | 10.000.000 |
| 3 | 11.800.000 | 10.000.000 |

Mã cũ luôn cộng 600.000đ mỗi năm vì tính lãi trên tiền gốc. Năm đầu đúng vì số dư đầu năm bằng tiền gốc. Các năm sau phải tính lãi trên số dư đã nhập lãi.

## 2. Phần ghép đúng

```python
previous = balance_after(principal, rate, years - 1)
return previous + previous * rate // 100
```

| Năm | Số dư đầu năm | Lãi | Số dư cuối năm |
|---|---:|---:|---:|
| 1 | 10.000.000 | 600.000 | 10.600.000 |
| 2 | 10.600.000 | 636.000 | 11.236.000 |
| 3 | 11.236.000 | 674.160 | 11.910.160 |

## 3. years = 0 và cơ sở đúng

Mã cũ gọi tiếp balance_after(principal, rate, -1), sau đó years giảm mãi nên không gặp cơ sở years == 1 và gây RecursionError. Cơ sở đúng là:

```python
if years == 0:
    return principal
```

## 4. Chạy tay history(10000000, 6, 2)

Tầng 0 trả về [10000000]. Tầng 1 thêm 10600000 vào list nhưng return kết quả của append(), tức None. Tầng 2 truy cập thuộc tính append trên None nên gây AttributeError trước khi tính đối số của append.

## 5. history sau khi sửa; số lời gọi

```python
def history(principal, rate, years):
    if years == 0:
        return [principal]
    balances = history(principal, rate, years - 1)
    previous = balances[-1]
    balances.append(previous + previous * rate // 100)
    return balances
```

Nếu gọi lại balance_after ở mỗi tầng k từ 1 đến n, với cơ sở 0, mỗi lần cần k + 1 lượt gọi balance_after. Tổng là n(n + 3)/2 lượt, cộng thêm n + 1 lượt gọi history. Thời gian là O(n²).

Bản sửa lấy phần tử cuối của list để tính năm tiếp theo, không gọi lại balance_after. Có n lời gọi đệ quy sau lời gọi đầu tiên, tức n + 1 lượt gọi history, và n lần tính lãi. Thời gian O(n), bộ nhớ O(n) cho ngăn xếp và list kết quả.

## 6. Làm tròn từng năm và làm tròn ở cuối

| Số tiền | Lãi suất | Số năm | Làm tròn từng năm | Làm tròn ở cuối |
|---:|---:|---:|---:|---:|
| 999 | 7% | 2 | 1142 | 1143 |

Năm 1: 999 + 999 * 7 // 100 = 1068.

Năm 2: 1068 + 1068 * 7 // 100 = 1142.

Nếu chỉ làm tròn ở cuối: 999 * 107 * 107 // 10000 = 1143.

Lãi lẻ bị loại bỏ ngay mỗi năm theo quy định ngân hàng nên không được tiếp tục sinh lãi trong năm sau.
