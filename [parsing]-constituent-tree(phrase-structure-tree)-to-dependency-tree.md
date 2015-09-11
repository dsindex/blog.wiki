- refer to [c2d.py](https://github.com/dsindex/blog/blob/master/c2d.py)
- steps
```
- read sejong tree bank corpus
- tokenize and filtering ill-formed data
- construct binary tree
- print constituent tree ( filtering )
- print dependency tree(under development)
```
- input file format
```
; 프랑스의 세계적인 의상 디자이너 엠마누엘 웅가로가 실내 장식용 직물 디자이너로 나섰다.
(S  (NP_SBJ (NP (NP_MOD 프랑스/NNP + 의/JKG)
                (NP (VNP_MOD 세계/NNG + 적/XSN + 이/VCP + ᆫ/ETM)
                    (NP (NP 의상/NNG)
                        (NP 디자이너/NNG))))
            (NP_SBJ (NP 엠마누엘/NNP)
                (NP_SBJ 웅가로/NNP + 가/JKS)))
        (VP (NP_AJT (NP (NP (NP 실내/NNG)
                        (NP 장식/NNG + 용/XSN))
                    (NP 직물/NNG))
                (NP_AJT 디자이너/NNG + 로/JKB))
            (VP 나서/VV + 었/EP + 다/EF + ./SF)))

; 목욕가운부터 탁자보, 냅킨, 앞치마까지 그가 디자인한 작품들에서 두드러지는 것은 색의 조화다.
(S  (NP_AJT (NP_AJT 목욕/NNG + 가운/NNG + 부터/JX)
        (NP_AJT (NP_CNJ 탁자보/NNG + ,/SP)
            (NP_AJT (NP_CNJ 냅킨/NNG + ,/SP)
                (NP_AJT 앞치마/NNG + 까지/JX))))
    (S  (NP_SBJ (VP_MOD (NP_AJT (S_MOD  (NP_SBJ 그/NP + 가/JKS)
                        (VP_MOD 디자인/NNG + 하/XSV + ᆫ/ETM))
                    (NP_AJT 작품/NNG + 들/XSN + 에서/JKB))
                (VP_MOD 두드러지/VA + 는/ETM))
            (NP_SBJ 것/NNB + 은/JX))
        (VP (NP_MOD 색/NNG + 의/JKG)
            (VNP 조화/NNG + 이/VCP + 다/EF + ./SF))))
```