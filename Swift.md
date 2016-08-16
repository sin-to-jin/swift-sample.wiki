## grammer

### 2つ目以降の引数には引数名を指定する
Swiftの場合、自然な英文になるようにするために2つ目以降の引数が必要であるらしい。`fizzbuzz 1 and max value 100.`というように読みとわかりやすいという風に

``` scala
def fizzBuzz(i:Int)=(i%3,i%5)match{
 case(0,0)=>"FizzBuzz"
 case(0,_)=>"Fizz"
 case(_,0)=>"Buzz"
 case _=>i
}
(minValue to maxValue).map(fizzBuzz).foreach(println)
```
例えばScalaではこのようにかくが，Swiftだと以下のようにかく

``` swift
func fizzBuzz(minValue:Int, andMaxValue maxValue:Int) -> () {
    for n in minValue...maxValue {
        let word: String = {
            if n % 15 == 0 {
                return "FizzBuzz"
            } else if n % 3 == 0 {
                return "Fizz"
            } else if n % 5 == 0 {
                return "Buzz"
            } else {
                return "\(n)"
            }
        }()
        print(word)
    }
}
fizzBuzz(1, andMaxValue: 100)
```

### イニシャライザについて
通常のメソッドコール時には、第2引数のみ指定するのが通例だが、コンストラクタで使う場合は、外部引数を省略した場合、内部引数と同じものが補完されるようになっている。なぜなら、理由は簡単で、通常第1引数の外部引数名を省略するとアンスコで補完され、外部からの呼び出しが可能となっているらしい。だが、コンストラクタでそれが行われると複数のコンストラクタが同じ意味を持ってしまい、コール不可になる。よって、コンストラクタの場合は、省略したら内部引数名==外部引数名となるわけである。

#### デフォルトイニシャライザについて
要素に初期化が行われている場合、`init{}`をオートで生成してくれる。

### nilで初期化する場合
型の明示化が必須

``` swift
var hoge:String? = nil
var fuga:Int? = nil
```

### Optional type
`?`, `!`

ぬるぽにしなければよい。例えば、取得時に`!`をわざわざ書くのが面倒なので

``` swift
var piyo:Int! = 999
```

こう書けば、次から使う時に変数に`!`を付ける必要はなくなる。なお、オプショナル型の変数は必ず`!`を末尾につける必要がある

## 継承
C系ではあるが、多重継承は不可。オーバライドするときは、`override`予約後をメソッドの前につける。  
extensionというものがあり、これは、クラスに定義した機能を後から追加するもの。これを使えば、Appleの既存Objective-Cのクラスに新しい機能を付与して使うことが可能

## MessageとかSNSとかでメッセージ飛ばせる時に出るモーダル
* `UIActivityViewController(activityItems,applicationActivities)`を生成し、これには画像とか設定可能、表示させるだけ 
 * activityItems: 文字列や画像を配列で設定
 * applicationActivities: 追加でサポートしたWebサービスに投稿する時に使える、自分のサービスに使えるか要調査
* 参考記事:http://qiita.com/nashirox/items/56894599013d712faa0a
* `presentViewController(presentViewControlle,animated,completion)`でモーダルビューを操作できる
 * presentViewController: モーダルビュー
 * animated
 * completion: モーダルビューの表示完了時に処理を入れる場合はこっちにクロージャで入れ込む。これは例えば簡単なものを

## Closure
``` swift
{() -> Void in print("hoge")}
{(fuga:Int) -> Int in return fuga*fuga}
```

## Protocol
雑に言えばinterfaceのようなもの。違いは以下の通り。実装しなくてもいいメソッドには`optional`を付与。Javaで言えば継承と実装がわかりやすく予約後の後につけるが、Swiftの場合はそういう決まりではなく、単純に継承、プロトコルという順番で宣言しておく。多重継承はできないが、多重実装は可能。

よくProtocolをどう付けていいかわからない時がある。そんな時は、自分が使う例えばUIKitのクラスとかの`delegate`を見てみれば良い。大抵optionalで何かを指定しろってなっている。

*Java*
``` java
interface Pet {void walked();}
interface Zoo {void training();}
class Animal {void eat(){System.out.println("food")};}
class Cat extends Animal implements Pet,Zoo {
 @Override void walked() {System.out.println("happy");}
 @Override void training() {System.out.println("good");}
}
```

*Swift*
``` swift
Protocol Pet {func walked()}
Protocol Zoo {optional func training()}
extension Zoo {func training(){print("good")}}
class Animal {func eat(){print("food")}}
class Cat:Animal,Pet,Zoo{func walked() {print("happy")}}
```

## Enum

``` swift
enum Season:Int {
 case Spring,case Summer,case Autumn,case Winter
 class func toString() -> String {
  return "Spring Summer Autumn Winter"
 }
}
let summer = Season.Summer.rawValue
let season = Season.toString()
```