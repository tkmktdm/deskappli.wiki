python mysql導入
URLメモ
https://techacademy.jp/magazine/18691?yclid=YJAD.1577671005.4f085UOdcq3NVi6RP_MIypQCYJKTMckcF2tzywk8ZKmffyar_F4f7o0PMgzhcu2BWSzBoWyc4zXlxV4-

mysql> create table testTable (
-> id int NOT NULL AUTO_INCREMENT PRIMARY KEY COMMENT "ID",
-> user_name VARCHAR(100) NOT NULL COMMENT "ユーザー名",
-> mail_address VARCHAR(200) NOT NULL COMMENT "メールアドレス",
-> password VARCHAR(100) NOT NULL COMMENT "パスワード",
-> created datetime DEFAULT NULL COMMENT "登録日",
-> modified datetime DEFAULT NULL COMMENT "更新日"
-> ) ENGINE=InnoDB DEFAULT CHARSET=utf8;