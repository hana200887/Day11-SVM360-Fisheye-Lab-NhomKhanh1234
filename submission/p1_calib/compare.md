# So sánh L với R

Chỉ số L/R là thứ tự box cao ≥ H=40 trong từng frame, theo thứ tự XML; bắt đầu từ 1.
Box L trong ignore_region được báo IGNORE_SCOPE, không tính SPURIOUS.

## adasind_019560.jpg
- L1+R3 edge BOX_GEOMETRY
- L2 center SPURIOUS
- L3 center SPURIOUS
- L4+R2 center BOX_GEOMETRY
- L5 center SPURIOUS
- R1 center MISSING
- R5 center MISSING
- R6 mid MISSING

## Theo zone
| zone | n_ref | matched | missing | spurious |
|---|---|---|---|---|
| center | 3 | 0 | 3 | 4 |
| mid | 2 | 1 | 1 | 0 |
| edge | 1 | 0 | 1 | 1 |
