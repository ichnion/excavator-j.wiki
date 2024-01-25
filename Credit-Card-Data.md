# Importing Credit Card and Pre-paid Card Data

Combining Credit Card or Pre-paid Card data with the Takeout's Location History can provide more information for spatial analytics. And the process of linking both data sets in either SQLite or PostgreSQL databases is quite straight forward when using SQL. 

### Getting Card Payment history data

Getting Credit Card data varies from one card company to another, but some companies or banks do  offer either a PDF or CSV download of a client's payment history. The screenshot below is that of a Visa card from `Mitsui-Sumitomo` card company. 


<img width="1060" alt="Screenshot 2024-01-25 at 22 50 51" src="https://github.com/ichnion/excavator-j/assets/68265868/f6f25440-47e8-4b83-a767-c3c0ebf448fd">

### Getting Suica Card Payment history data

For Pre-paid cards such as `Suica`, there are mobile apps that are able to extract the payment history of a physical Suica card and create a CSV file that contains the data. For an Apple IOS device, [this app](https://ic-reader.com/) can be used. And for an Android device, [this app](https://play.google.com/store/apps/details?id=yanzm.products.suicareader&hl=ja&gl=US) can be used. The process of extracting the Suica payment history and creating the CSV file is also quite straightforward, and both apps give detailed instructions on how it is down.


### Importing the CSV data into PostgreSQL



```sql
drop table if exists suica;
create table suica (
 連番 text,
 日付 timestamp,
 出金 numeric,
 入金 numeric,
 残高 numeric,
 乗車駅名 text,
 乗車駅の路線名 text,
 乗車駅の社名 text,
 降車駅名 text,
 降車駅の路線名 text,
 降車駅の社名 text,
 処理種別 text,
 メモ text,
 カード識別子 text
);

\copy suica from Suica.csv HEADER DELIMITER ',' CSV;
```