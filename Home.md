开始
/* 无论是你自己写JDBC还是通过连接池，你首先得有一个操作的connection */
Connection con;

/* 初始化mysql数据库操作器 */
Mdao dao=new MysqlDao(con);

/* 通过ID查找单条记录 */
Integer id=1;
Map<String,String> data=dao.table("table_name").find(id);

/* 通过条件查找多条记录 */
Map<String,Object> map=new HasMap<String,Object>;
map.put("state",1);
map.put("name","tiky");

List<Map<String,String>> list=dao.table("table_name").where(map).select();

/* 如果要排序或者限制长度呢 */
List<Map<String,String>> list=dao.table("table_name").where(map).order("id desc").limit(10).select();

还没写完，有空再写..