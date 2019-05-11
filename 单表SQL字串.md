* ### 单表SQL字串
   * #### 参照实体类：
    ``` C#
        [Table("tb_student",SqlType.MySql)]
        public class Student : IVasilyNormal
        {
            [PrimaryKey]
            public int oid { get; set; }


            [NoRepeate]
            public long student_id { get; set; }


            public int age { get; set; }
            public string name { get; set; }


            [Column("create time")]
            public int create_time { get; set; }
            [Column("last time")]
            public int update_time { get; set; }

       
            [Ignore]
            public string[] Children;

        }
    ```
   * #### 解析结果：
      * ##### 主键与表：

      ``` C#
            Primary             =      "oid";
            Table               =      "tb_student";
      ```

      * ##### 数量查询：

      ``` C#
            SelectCount         =      "SELECT COUNT(*) FROM `tb_student`";
            SelectCountWhere    =      "SELECT COUNT(*) FROM `tb_student` WHERE";
      ```

      * ##### 重复查询：

      ``` C#
            RepeateCount         =      "SELECT COUNT(*) FROM `tb_student` WHERE `student_id`=@student_id";
            RepeateId            =      "SELECT `oid` FROM `tb_student` WHERE `student_id`=@student_id";
            RepeateEntities      =      "SELECT * FROM `tb_student` WHERE `student_id`=@student_id";
      ```

      * ##### 查询语句：

      ``` C#
            SelectAll            =      "SELECT * FROM `tb_student`";
            SelectAllWhere       =      "SELECT * FROM `tb_student` WHERE";
            SelectAllIn          =      "SELECT * FROM `tb_student` WHERE `oid` IN @keys";
            SelectAllByPrimary   =      "SELECT * FROM `tb_student` WHERE `oid`=@oid";           
      ```
      * ##### 更新语句：

      ``` SQL
            UpdateAllWhere       =      "UPDATE `tb_student` SET `Children`=@Children,`student_id`=@student_id,`name`=@name,`age`=@age,`last time`=@update_time,`create time`=@create_time WHERE";
            UpdateAllByPrimary   =      "UPDATE `tb_student` SET `Children`=@Children,`student_id`=@student_id,`name`=@name,`age`=@age,`last time`=@update_time,`create time`=@create_time WHERE `oid`=@oid";        
      ```
      * ##### 插入语句：

      ``` SQL
            InsertAll            =      "INSERT INTO `tb_student` (`Children`,`student_id`,`name`,`age`,`last time`,`create time`)VALUES(@Children,@student_id,@name,@age,@update_time,@create_time)";
      ```
      * ##### 删除语句：

      ``` SQL
            DeleteWhere          =      "DELETE FROM `tb_student` WHERE";
            DeleteByPrimary      =      "DELETE FROM `tb_student` WHERE `oid`=@oid";
      ```

   * #### 程序调用：

    ```C#
        SqlEntites<Student>.InsertAll;
    ```
