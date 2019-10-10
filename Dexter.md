# Automatically Translating Image Processing Libraries to Halide
- [論文](https://homes.cs.washington.edu/~maazsaf/papers/sigasia19.pdf)
- [ポータルページ](https://dexter.uwplse.org/)

## TL;DR
- C++からHalideへの変換ツールを開発した
- 

## Dexter

## 4. Synthesizeの流れ
ここでのSynthesizeは、C++プログラムからDexterの中間表現あるいはHalideプログラムに変換することを指している模様。

### 1. ROI
- ループの範囲を導出。
  - つまりPolyhedralにおけるIteration Domain
- ループの範囲が決まっているため、Halideに変換する際はupdate節でRDomを使用する。
  - pure definitionは基本的にundef。

### 2. Terminal Mapping
- 式における項の導出
  - PolyhedralにおけるMemoryAccessFunctionに近いが、定数項などもここで求める

### 3 Computation
- Terminal間の演算子の導出

## 5. Implementation
### C++のサポート
- 型
  - 要素型はプリミティブ型のみサポート
  - 配列は言語標準の配列とポインタのみサポート
    - std::vectorとかは非サポート
- ループ
  - for, while, doなどの異なるループ識別子に対応
  - ループ伝搬依存がある場合でもOK
  - while(true) {} の形のループにnormalizeしているっぽい

