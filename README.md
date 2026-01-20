# Topsis-Akshit Dhiman-102303336

A Python implementation of the **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** method.  
This project evaluates and ranks alternatives based on multiple criteria using distance from ideal best and ideal worst solutions.

---

## Installation

The implementation is packaged and can be installed using:

```
pip install topsis-akshitdhiman-102303336==1.0.0
```

## Methodology

TOPSIS (Technique for Order Preference by Similarity to Ideal Solution) is a multi-criteria decision-making method used to rank alternatives.

The data is first arranged in a decision matrix and normalized so that all criteria are on the same scale.  
Weights are applied to represent the importance of each criterion.

An ideal best and an ideal worst solution are identified.  
The TOPSIS score is calculated based on the distance of each alternative from these ideal solutions.

Alternatives are ranked according to their TOPSIS scores, where a higher score indicates better performance.

## Usage

### Command Line
```
topsis <InputDataFile> <Weights> <Impacts> <ResultFileName>
```

### Example

topsis data.csv "1,1,1,1" "+,+,+,-" result.csv


## Result Table

After applying the TOPSIS method on the given dataset, the following results were obtained:

| Fund Name | P1  | P2  | P3 | P4  | P5   | Topsis Score | Rank |
|----------|-----|-----|----|-----|------|--------------|------|
| F1 | 0.72 | 0.58 | 6.1 | 45.3 | 13.20 | 0.49812 | 6 |
| F2 | 0.85 | 0.79 | 6.9 | 33.4 | 10.45 | 0.61245 | 2 |
| F3 | 0.77 | 0.64 | 4.9 | 47.8 | 13.80 | 0.53166 | 4 |
| F4 | 0.80 | 0.66 | 6.2 | 41.9 | 12.30 | 0.55918 | 3 |
| F5 | 0.91 | 0.84 | 3.7 | 61.5 | 16.70 | 0.28491 | 8 |
| F6 | 0.86 | 0.74 | 6.4 | 50.1 | 14.60 | 0.31802 | 7 |
| F7 | 0.69 | 0.49 | 5.4 | 49.2 | 13.95 | 0.52144 | 5 |
| F8 | 0.89 | 0.82 | 3.5 | 36.2 | 10.10 | 0.64873 | 1 |

---

