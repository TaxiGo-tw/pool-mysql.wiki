# 2.2.2

connection斷線會fail, pool會在下次request嘗試重新連線

# 2.2.1

priority小的優先
```
pool.connection({ priority: 5})
```
# 2.2.0

#### Stream query

* 如果需要row lock的情況下使用, 請再多注意
* 查不到東西時onValue不會被call

```javascript=
await Trips
  .SELECT()
  .FROM()
  .LEFTJOIN('user_info on user_info.uid = trips.user_id')
  .LIMIT(25)
  .PRINT()
  // 不支援populate(), 因為populate本質上是多個query
  .NESTTABLES()
  .MAP(data => {
    const trip = data.trips
    trip.user = data.user_info
    return trip
  })
  .stream({
    connection, //optional, 預設自己生一個用完丟掉
    //可定義一次吐幾個row出來, 
    //default to 1, 
    //一個時給object, 大於1時給array
    highWaterMark: 5, 
    onValue: async (rows, _) => {
  	  console.error(33333, !!rows)
    },
    onEnd: (error) => console.log('onEnd')
  })
```

onValue可選擇是否用async/await 或callback
```javascript=
// 想做的事做完則done()讓下一輪被call
// 適用於使用callback的情境
onValue: (rows, done) => {
    console.log(rows.length)
    done()
  },
	
// 掛成 Async Function則不需要done()
onValue: async (rows, _) => {
    console.log(rows.length)
  },
```

#### Encrypt

* 新增一個跟`DECRYPT()`一樣的用法
* 原本寫在SET()的方式在之後淡出

```javascript=
UserInfo
  .UPDATE()
  .SET(value)
  ...
  .ENCRYPT('name') 
  .exec()
```

# 2.1.0

##### 指定優先權

priority: 預設5, 低的優先
```javascript=
pool.connection({ priority: 1 })
```

# 2.0.0

#### 大改

![](https://i.imgur.com/UiYBH9U.png)

---

#### Pool

*  可以產生多個pool
    1.  每個pool底下有各自的 writer/reader pool 是分開的
        *  所以連線設定也是分開的
    2.  不同的pool產生的connection依照options指向各自的DB instance
    3.  可對pool限制其connection只產生writer (for 非讀寫分離環境)

#### Connection

*  connection可以任意產生且無限制, 想拿就盡量拿
	* 有query, beginTransaction或是 genReader() 時 
	    1.  會判斷sql statment是要用writer或rider
	        *  之後嘗試跟Manager拿真正的mysql connection並連線
	    2.  於是 api 的 Handled() 可隨意使用,反正還沒使用就沒有真正的連線
	    3.  這時候 connection.writer (或.reader)才會變成不是`undefined`
	        * `所以拿到connection第一行就跑 connection.writer.q() 會fail不意外`
	          * 改用 connection.forceWriter.q

#### Schema

*  Schema依照帶入的connection指向不同的DB instance (Beta)
    *  預設為主要pool, 就是require('pool-mysql') 那一個

---

-  MySQL的 Error`Too many connections` (達到DB connection上限) 會去排隊等別的mysql connection release

*  多個function [deprecated](https://github.com/TaxiGo-tw/pool-mysql/search?q=deprecated) 建議早晚換掉 (若還沒看到則為還沒進master)

*  class 分層改動
    * 許多從connection._pool去拿的東西已不存在
    * log 顯示變多層 `[Pool:1] [Connection:95929] [Writer:1]` pool 1號的connection 95929 使用 wrtier 1號

* event 改格式、新增 `warn` `err`

---

#### 主要差別範例

* 所有沒帶的都會以預設為主(從主要pool抄過來)

```javascript=
const options = {
  writer: {
    host: process.env.HOST2,
    database: process.env.DB2
  },
  reader: {
    host: process.env.HOST2,
    database: process.env.DB2
  },
  // pool層可做限制, 沒有讀寫分離時使用可節省connection
  forceWriter: true
}

const pool2 = pool.createPool({ options })
```

* 依據connection對不同DB做操作, 不帶則一樣使用原始pool產生connection
```javascript=
const connection = pool2.connection()
await Trips.....exec(connection) //對pool2 options內的db作用
```

* 也可另外指定 cache 用的redis client, 但暫且用不到所以也沒測過
```javascript=
const pool2 = pool.createPool({ options, redisClient })
```

* 長一樣的option會拿到同一個pool實體
* 區分方式為 options.writer.host + options.reader.host + options.database
* 以下兩個會是同一個

```javascript=
const pool2 = pool.createPool({ options })
const pool3 = pool.createPool({ options }) 
```
