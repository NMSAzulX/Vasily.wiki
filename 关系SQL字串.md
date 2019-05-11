* ### 关系SQL字串
   * #### 参考普通实体类
    ``` C#
        [Table("tb_class",SqlType.MySql)]
        public class Class : IVasilyNormal
        {
            [PrimaryKey]
            public int cid { get; set; }


            public string name { get; set; }


            [Column("create time")]
            public int create_time { get; set; }
        }
    ```
   * #### 参考关系实体类
    ``` C#
        [Table("tb_student_class",SqlType.MySql)]
        public class StudentAndClass 
        {
            [PrimaryKey]
            public int rid { get; set; }


            //若不传"cid", 则默认使用Class的主键
            [Relation(typeof(Class), "cid")]
            public int class_id{ get; set; }


            //student_id并没有对应学生的id,而是对应了学生表里student_id
            [Relation(typeof(Student), "student_id")]
            public int student_id{ get; set; }
        }
    ```

   * #### 解析结果：
      * ##### 主键与表：

      ``` C#
            Primary             =      "rid";
            Table               =      "tb_student_class";
      ```

      * ##### 数量查询：

      ``` C#
            CountFromSource     =      "SELECT COUNT(*) FROM `tb_student` AS `V_tb_student_TA` INNER JOIN `tb_student_class` AS `V_tb_student_class_TB` ON `V_tb_student_TA`.`student_id`=`V_tb_student_class_TB`.`student_id` AND `V_tb_student_class_TB`.`class_id`=@cid";
            CountFromTable      =      "SELECT COUNT(*) FROM `tb_student` AS `V_tb_student_TA` INNER JOIN `tb_student_class` AS `V_tb_student_class_TB` ON `V_tb_student_TA`.`student_id`=`V_tb_student_class_TB`.`student_id` AND `V_tb_student_class_TB`.`class_id`=@class_id";
      ```

      * ##### 查询语句：

      ``` C#
            GetFromSource        =      " SELECT * FROM `tb_student` AS `V_tb_student_TA` INNER JOIN `tb_student_class` AS `V_tb_student_class_TB` ON `V_tb_student_TA`.`student_id`=`V_tb_student_class_TB`.`student_id` AND `V_tb_student_class_TB`.`class_id`=@cid";
            GetFromTable         =      "SELECT * FROM `tb_student` AS `V_tb_student_TA` INNER JOIN `tb_student_class` AS `V_tb_student_class_TB` ON `V_tb_student_TA`.`student_id`=`V_tb_student_class_TB`.`student_id` AND `V_tb_student_class_TB`.`class_id`=@class_id";          
      ```
      * ##### 更新语句：

      ``` SQL
            ModifyFromSource     =      "UPDATE `tb_student_class` SET `student_id`=@student_id WHERE `class_id`=@cid";
            ModifyFromTable      =      "UPDATE `tb_student_class` SET `student_id`=@student_id WHERE `class_id`=@class_id";        
      ```
      * ##### 插入语句：

      ``` SQL
            AddFromSource        =      "INSERT INTO `tb_student_class` (`student_id`,`class_id`)VALUES(@student_id,@cid)";
            AddFromTable         =      "INSERT INTO `tb_student_class` (`student_id`,`class_id`)VALUES(@student_id,@class_id)";
      ```
      * ##### 删除语句：

      ``` SQL
            DeletePreFromSource  =      "DELETE FROM `tb_student_class` WHERE `student_id`=@student_id";
            DeleteAftFromSource  =      "DELETE FROM `tb_student_class` WHERE `class_id`=@cid";

            DeletePreFromTable   =      "DELETE FROM `tb_student_class` WHERE `student_id`=@student_id";
            DeleteAftFromTable   =      "DELETE FROM `tb_student_class` WHERE `class_id`=@class_id";
      ```

   * #### 程序调用：

    ```C#
        RelationSql<Student, StudentAndClass, SchoolClass>.GetFromSource;
    ```
