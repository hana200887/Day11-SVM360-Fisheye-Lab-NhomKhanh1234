# So sánh L với R

Chỉ số L/R là thứ tự box cao ≥ H=40 trong từng frame, theo thứ tự XML; bắt đầu từ 1.
Box L trong ignore_region được báo IGNORE_SCOPE, không tính SPURIOUS.

## adasind_145860.jpg
## adasind_167700.jpg
- L6 mid IGNORE_SCOPE
- L2 center SPURIOUS
- L3+R4 center BOX_GEOMETRY
- L7 mid SPURIOUS
- R3 mid MISSING
- R5 center MISSING
- R7 center MISSING
- R8 center MISSING
- R9 mid MISSING
## adasind_199770.jpg
- L7 mid IGNORE_SCOPE
- L4 center SPURIOUS
- L6 mid SPURIOUS
- R3 mid MISSING
- R4 mid MISSING
- R5 edge MISSING
- R6 edge MISSING
- R7 mid MISSING

## Theo zone
| zone | n_ref | matched | missing | spurious |
|---|---|---|---|---|
| center | 9 | 5 | 4 | 3 |
| mid | 7 | 2 | 5 | 2 |
| edge | 4 | 2 | 2 | 0 |
