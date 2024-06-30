### union-find
```swift

var parent: [Int] = (0..<n).map { $0 }

func find(_ x: Int) -> Int {
  if parent[x] == x { return x }
  parent[x] = find(parent[x])
  return parent[x]
}

func union(_ a: Int, _ b: Int) {
  let parentOfA = find(a)
  let parentOfB = find(b)
  
  if a < b {
    parent[parentOfB] = parentOfA
  } else {
    parent[parentOfA] = parentOfB
  }
}

```

### DP
- 문제를 잘게 쪼개서, 가장 작은 단위로 분할하여 문제를 해결
- 작은 단위로 쪼개진 문제들은, 상위 문제를 해결하는 데 **재사용** 됨
- **Memoization** 기법을 사용함
> F(x)를 무엇으로 둘 지 고민하자. <br/>
> F(x)를 점화식으로 나타내야 한다.
