### NodeJS 相关操作
安装
```shell
## 安装
npm i mysql

## 查看 mysql
npm view mysql

## 查找 mysql
npm search mysql
```


### NodeJS 操纵 MySQL

```javascript
const mysql = require('mysql');

const connection = mysql.createConnection({
    host: 'localhost',
    user: 'root',
    password: '123456',
    database: 'test'
});

//创建一个数据库连接池
// mysql.createPool();


// 事务的支持
// connection.beginTransaction();
// connection.rollback();
// connection.submit();

connection.connect((error)=> {
    if(error) {
        console.log(error);
        throw error;
    }
    console.log('connection is successful!');
    // connection.end(); //关闭

    const id = 101;
    const name = 'node';

    //插入字段
    connection.query('insert into test set ?', {
        id: id,
        name: name
    }, (error, result) => {
        if(error) {
            console.log('insert error:[{}]', error);
            throw error;
        }

        console.log(result);
        //执行查询
        connection.query('select * from blog_tag', (error, result) => {
            if(error) {
                console.log('query error', error);
                throw error;
            }
            console.log(result);
        });
        connection.end((error) => {
            //关闭数据库连接

        });

    });

});
```
