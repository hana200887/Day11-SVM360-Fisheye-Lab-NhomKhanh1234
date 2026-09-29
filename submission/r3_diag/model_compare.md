# L / R / M

L/R/M là thứ tự box in-scope theo XML của từng frame.

## adasind_145860.jpg
- L2+R1+M1: LRM (center)
- L1+R2+M2: LRM (mid)
## adasind_167700.jpg
- L1+R1+M1: LRM (center)
- L5+R6: LR_noM (edge)
- L4+R2+M7: LRM (mid)
- L2: L_only (center)
- L3: L_only (center)
- L7: L_only (mid)
- R3+M3: RM_noL (mid)
- R4+M4: RM_noL (center)
- R5+M6: RM_noL (center)
- R7: R_only (center)
- R8+M9: RM_noL (center)
- R9: R_only (mid)
- M5: M_only (mid)
- M8: M_only (mid)
## adasind_199770.jpg
- L1+R1+M1: LRM (center)
- L2+R8: LR_noM (center)
- L3+R2: LR_noM (edge)
- L5+R9+M3: LRM (center)
- L4: L_only (center)
- L6: L_only (mid)
- R3+M10: RM_noL (mid)
- R4: R_only (mid)
- R5: R_only (edge)
- R6: R_only (edge)
- R7: R_only (mid)
- M4: M_only (edge)
- M5: M_only (edge)
- M6: M_only (mid)
- M8: M_only (edge)
- M9: M_only (mid)
- M11: M_only (center)
- M12: M_only (center)
- M13: M_only (center)

## Zone × cell
| zone | LRM | LR_noM | LM_noR | L_only | RM_noL | R_only | M_only |
|---|---|---|---|---|---|---|---|
| center | 4 | 1 | 0 | 3 | 3 | 1 | 3 |
| mid | 2 | 0 | 0 | 2 | 2 | 3 | 4 |
| edge | 0 | 2 | 0 | 0 | 0 | 2 | 3 |
