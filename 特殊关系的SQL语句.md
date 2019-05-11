* ### 关系SQL字串
   * #### 参考普通实体类
    ``` C#
        [Table("tb_city",SqlType.MySql)]
        public class City
        {
            [PrimaryKey]
            [Relation(typeof(City))]
            public int id { get; set; }
            public string name{get;set;}


            //让parent_id指向自身
            [Relation(typeof(City_Anyname), "id")]
            public int parent_id{ get; set; }
        }

        //这里使用City_+任意名字作为City自身的扩展，以使关系引擎解析时，让parent_id指向自身
        public class City_Anyname{}
    ```

   * #### 解析结果：
      * ##### 主键与表：

      ``` C#
            Primary             =      "id";
            Table               =      "tb_city";
      ```

      * ##### 数量查询：

      ``` C#
            CountFromSource     =      "SSELECT COUNT(*) FROM `tb_city` AS `V_tb_city_TA` INNER JOIN `tb_city` AS `V_tb_city_TB` ON `V_tb_city_TA`.`id`=`V_tb_city_TB`.`id` AND `V_tb_city_TB`.`parent_id`=@id";
            CountFromTable      =      "SELECT COUNT(*) FROM `tb_city` AS `V_tb_city_TA` INNER JOIN `tb_city` AS `V_tb_city_TB` ON `V_tb_city_TA`.`id`=`V_tb_city_TB`.`id` AND `V_tb_city_TB`.`parent_id`=@parent_id";
      ```

      * ##### 查询语句：

      ``` C#
            GetFromSource        =      "SELECT * FROM `tb_city` AS `V_tb_city_TA` INNER JOIN `tb_city` AS `V_tb_city_TB` ON `V_tb_city_TA`.`id`=`V_tb_city_TB`.`id` AND `V_tb_city_TB`.`parent_id`=@id";
            GetFromTable         =      "SELECT * FROM `tb_city` AS `V_tb_city_TA` INNER JOIN `tb_city` AS `V_tb_city_TB` ON `V_tb_city_TA`.`id`=`V_tb_city_TB`.`id` AND `V_tb_city_TB`.`parent_id`=@parent_id";          
      ```
      * ##### 更新语句：

      ``` SQL
            //因为主键不能更改因此生成的是一个没有灵魂的语句
            ModifyFromSource     =      "WHERE `parent_id`=@id";
            ModifyFromTable      =      "WHERE `parent_id`=@parent_id";        
      ```
      * ##### 插入语句：

      ``` SQL
            AddFromSource        =      "INSERT INTO `tb_city` (`parent_id`)VALUES(@id)";
            AddFromTable         =      "INSERT INTO `tb_city` (`parent_id`)VALUES(@parent_id)";
      ```
      * ##### 删除语句：

      ``` SQL
            DeletePreFromSource  =      "DELETE FROM `tb_city` WHERE `id`=@id";
            DeleteAftFromSource  =      "DELETE FROM `tb_city` WHERE `parent_id`=@id";

            DeletePreFromTable   =      "DELETE FROM `tb_city` WHERE `id`=@id";
            DeleteAftFromTable   =      "DELETE FROM `tb_city` WHERE `parent_id`=@parent_id";
      ```

   * #### 程序调用：

    ```C#
        RelationSql<City, City, City_Anyname>.GetFromSource;
    ```
