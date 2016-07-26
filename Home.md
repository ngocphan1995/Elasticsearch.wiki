
<h1>Các lệnh cần chú ý trong tìm kiếm bằng elasticsearch</h1><br/>
###  1.Kết nối:
$hosts = [
    '10.0.0.124:9200'
];<br/>
$client = Elasticsearch\ClientBuilder::create()->setHosts($hosts)
    ->setRetries(0)
->build();<br/>
Trong đó: '10.0.0.124=>địa chỉ ip của host elasticsearch,9200:cổng kết nối<br/>
### 2.Khai báo mảng 
$params = [<br/>
    'index' => $db_config['elas_index'],<br/>
    'type' => NV_PREFIXLANG . '_' . $module_data . '_rows',<br/>
];<br/>
### 3.Thêm dữ liệu vào elasticsearch
if(isset($db_config['elas_host']))  {<br/>
				/*Thêm vào elasticsearch */
				$body_contents = $db_slave->query('SELECT bodyhtml, sourcetext, imgposition, copyright, allowed_send, allowed_print, allowed_save, gid FROM ' . NV_PREFIXLANG . '_' . $module_data . '_detail where id=' . $rowcontent['id'])->fetch();<br/>
				$rowcontent = array_merge($rowcontent, $body_contents);<br/>
				$module_data = 'news';<br/>
				$params = [
				'index' => $db_config['elas_index'],
				'type' => NV_PREFIXLANG . '_' . $module_data . '_rows',
				'id' =>0,
				'body' => []
				];<br/>
				//Index a document: Thêm mới 1 row
				$params['id'] = $rowcontent['id'];//gán id=id của rowcontent khi vừa thêm<br/>
				$params['body'] = $rowcontent;//gán body=body của rowcontent<br/>
				$response = $client->index($params);<br/>
### 4.Sửa dữ liệu trong elasticsearch

//Sua trong elasticsearch
<code>
				if(isset($db_config['elas_host']))  {
				$body_contents = $db_slave->query('SELECT bodyhtml, sourcetext, imgposition, copyright, allowed_send, allowed_print, allowed_save, gid FROM ' . NV_PREFIXLANG . '_' . $module_data . '_detail where id=' . $rowcontent['id'])->fetch();
        		$rowcontent = array_merge($rowcontent, $body_contents);

        		$params = array( );
				$params['index'] = $db_config['elas_index'];
				$params['type'] = NV_PREFIXLANG . '_' . $module_data . '_rows';
				$params['id'] = $rowcontent['id'];//gan id= id cua rowcontent
				$params['body']['doc'] = $rowcontent;//gan body=body cua rowcontent phai để dạng này $params['body']['doc'] nó mới cho update
				$result_search = $client->update( $params );
				}
</code>