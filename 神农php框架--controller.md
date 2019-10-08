//加载模型类
$this->load->model('blog/default');
//调用模型函数
$result_array = $this->blog_default_model->getUser(1);
//加载语言类
$this->load->lang('blog/default');
//获取语言的key
$data['username'] = $this->lang->get_key('username');
//显示错误
show_error(array('error_title'=>'发生了错误','error_message'=>'函数已经取出！'));
//字符串处理函数
echo mb_strlen('神农PHP框架');

//测试分页类
$pag_config['url'] = 'http://127.0.0.1/shennongphp/index.php?route=blog/default&page={page}';
$pag_config['total'] = 200;
$pag_config['page'] = 1;
$pag_config['limit'] = 20;
$pag = new Pag($this->lang, $pag_config);
echo $pag->get_link();

//测试图片类
$pic = new Pic(UPLOAD_PATH . 'shennongphplogo - 2019-10-02 - 17-39-01.png');
$pic->resize(100, 100);
$pic->save(PIC_PATH . 'shennongphplogo.png');

//测试加密类
$encrypt = new Encryp();
$encrypt_str = $encrypt->encrypt('abc', 'hello world!');
$decrypt_str = $encrypt->decrypt('abc', $encrypt_str);

//测试发邮件类 smpt 或 mall
$mail = new Email('smtp');
$mail->parameter = '';
$mail->smtp_hostname = 'smtp.qq.com';
$mail->smtp_username = '@qq.com';
$mail->smtp_password = html_entity_decode('', ENT_QUOTES, 'UTF-8');
$mail->smtp_port = 25;
$mail->smtp_timeout = 5;

$mail->setTo('@qq.com');
$mail->setFrom('@qq.com');
$mail->setSender('@qq.com');
$mail->setSubject('测试邮件类!!!');
$mail->setText('测试邮件类--正文!!!');
$mail->send();

//调用twig模板并输出
$this->res->setExp($this->load->view('blog/default', $data));