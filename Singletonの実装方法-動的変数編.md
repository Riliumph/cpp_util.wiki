# Singletonの実装方法 動的所変数編

`static`なローカル変数ではデメリットがあるというので、では動的変数を使ってやろうではないか。

## 具体的な実装

```c++
class Foo {
private:
    Foo() = default;
    ~Foo() = default;

    static Foo* instance;

public:
    Foo(const Foo&) = delete;
    Foo& operator=(const Foo&) = delete;
    Foo(Foo&&) = delete;
    Foo& operator=(Foo&&) = delete;

    static Foo& get_instance() {
        return *instance;
    }

    static void create() {
        if (!instance) {
            instance = new Foo;
        }
    }

    static void destroy() {
        delete instance;
        instance = nullptr;
    }
};

Foo* Foo::instance = nullptr;
```

## pros/cons

- pros
  1. インスタンスの生成を遅延評価できる。
  1. インスタンスの寿命を制御しやすい
- cons
  1. 色々書く必要がある

## デメリット

インスタンスの寿命を制御するために、いろいろ書かないとダメ。

おおーい！  
静的変数は書かないから楽だね～。でも機能足りないねとか言ってたのに、書くのはそれはそれで文句かい！？  
と、しかし、これは事実だ。

データキャッシュ、コネクションプール、システム設定、etc...  
パッと考えただけでも３つも制御を書くのは面倒だ。

一つの実装バグを直したら、全部治ってほしい。

## どうすれば気に入るんだい？

ということで、templateを使ったmozc式の紹介だよ。
