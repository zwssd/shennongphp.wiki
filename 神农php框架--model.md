//加载缓存
$user_data = $this->cache->get('blog.default.user');
if(!$user_data){
//数据模型 array 或 object
$results = $this->db->query('select * from test','array');
$user_data = $results->query;
//加载缓存
$this->cache->set('blog.default.user',$user_data);
}
//返回值
return $user_data;