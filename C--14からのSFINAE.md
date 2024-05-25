# C++14からのSFINAE

## TL;DR

```cpp
typename = typename std::enable_if <std::is_base_of   <std::chrono::duration<typename TimeUnit::rep, typename TimeUnit::period>, TimeUnit>::value>::type
typename = typename std::enable_if_t<std::is_base_of_v<std::chrono::duration<typename TimeUnit::rep, typename TimeUnit::period>, TimeUnit>>
```

`std::is_base_of`は、型追跡の結果として`value`が定義されているかどうかをチェックするテンプレート関数である。  
`value`が定義されていない`struct`に辿り着いてしまったらコンパイルエラーになる。  
`std::is_base_of_v`を使うことで、`::value`の記述が無くなった。  
つまり、`std::is_base_of_v<T,U>` = `std::is_base_of<T,U>::value`ということになる。

`std::enable_if`は、型追跡の結果として`type`が定義されているかどうかをチェックするテンプレート関数である。  
`type`が定義されていない`struct`に辿り着いてしまったらコンパイルエラーになる。  
`std::enable_if_t`を使うことで、`::type`の記述が無くなった。  
つまり、`std::enable_if_t<T,U>` = `std::enable_if<T,U>::type`ということになる。

まぁ、少し記述量が減るか……？

## std::enable_if vs std::enable_it_t

`chrono`ディレクトリで指定した周期でスリープするような関数を定義している。

```cpp
template<
  uint32_t Hz,
  typename TimeUnit,
  typename = typename std::enable_if<std::is_base_of<std::chrono::duration<typename TimeUnit::rep, typename TimeUnit::period>, TimeUnit>::value>::type>
>
TimeUnit
sleep(std::chrono::system_clock::time_point start,
      std::chrono::system_clock::time_point end)
{
  constexpr auto TPP = time_per_period<Hz, TimeUnit>();
  auto elapsed_time = std::chrono::duration_cast<TimeUnit>(end - start);
  auto sleep_time = TimeUnit(TPP - elapsed_time.count());
  std::this_thread::sleep_for(sleep_time);
  return sleep_time;
}
```

長いのでC++14で定義された`std::enable_if_t`や`std::is_base_of_v`を使ってもっと簡便に書いてみる。

```cpp
template<
  uint32_t Hz,
  typename TimeUnit,
　typename = typename std::enable_if_t<std::is_base_of_v<std::chrono::duration<typename TimeUnit::rep, typename TimeUnit::period>, TimeUnit>>
>
TimeUnit
sleep(std::chrono::system_clock::time_point start,
      std::chrono::system_clock::time_point end)
{
  constexpr auto TPP = time_per_period<Hz, TimeUnit>();
  auto elapsed_time = std::chrono::duration_cast<TimeUnit>(end - start);
  auto sleep_time = TimeUnit(TPP - elapsed_time.count());
  std::this_thread::sleep_for(sleep_time);
  return sleep_time;
}
```
