
<h1>Các lệnh cần chú ý trong tìm kiếm bằng elasticsearch</h1><br/>
 tham khảo tại trang:https://github.com/elastic/elasticsearch-php
***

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
//Sua trong elasticsearch</br>
	if(isset($db_config['elas_host'])) </br>
 {$body_contents = $db_slave->query('SELECT bodyhtml, sourcetext, imgposition, copyright, allowed_send, allowed_print,allowed_save, gid FROM ' . NV_PREFIXLANG . '_' . $module_data . '_detail where id=' . $rowcontent['id'])->fetch();

        $rowcontent = array_merge($rowcontent, $body_contents);
        $params = array( );
	$params['index'] = $db_config['elas_index'];
	$params['type'] = NV_PREFIXLANG . '_' . $module_data . '_rows';
	$params['id'] = $rowcontent['id'];//gan id= id cua rowcontent
	$params['body']['doc'] = $rowcontent;//gan body=body cua rowcontent phai để dạng này $params['body']['doc'] nó mới cho update
	$result_search = $client->update( $params );
				}
</code>
### 5.Xóa dữ liệu bằng elasticsearch

 `/*kết nối host*/`<br/>
`if(isset($db_config['elas_host']))  {`</br>
 			`$hosts = array( $db_config['elas_host'] . ':' . $db_config['elas_port'] );`</br>
			`$client = Elasticsearch\ClientBuilder::create( )->setHosts( $hosts )->setRetries( 0 )->build();`</br>
			`/*Xóa dữ liệu trong elasticsearch*/`</br>
			`$params = [`
				`'index' => $db_config['elas_index'],`
				`'type' => NV_PREFIXLANG . '_' . $module_data . '_rows',`
				`'id' => $id,`
					`];`</br>
			`/*Xóa dữ liệu*/`</br>
			`$response = $client->delete($params);`</br>
 `}`
### 7.Tìm kiếm dữ liệu bằng elasticsearch
/*kết nối host*/
	$hosts = array( $db_config['elas_host'] . ':' . $db_config['elas_port'] );
	$client = Elasticsearch\ClientBuilder::create( )->setHosts( $hosts )->setRetries( 0 )->build();
	/*----------------end----------*/
	$params = [
    'index' => $db_config['elas_index'],
    'type' => NV_PREFIXLANG . '_' . $module_data . '_rows',
    ];

	$search_elastic=array();
	//tìm kiếm theo bodytext,author,title
	$key_elastic_search=$db_slave->dblikeescape($q);
	if($stype == 'bodytext' or $stype == 'author' or $stype == 'title')
		{
		    if ($stype == 'bodytext') {
				//match:tim kiem theo 1 truong
				$search_elastic=[
				'should'=> [
		        'match'=>['bodyhtml'=>$key_elastic_search ]
		            ],
		          ];

				}
			elseif ($stype == 'author') {
				$search_elastic=[
				'should'=> [
		        'match'=>['author'=>$key_elastic_search ]
		            ],
		          ];

			}
			elseif ($stype == 'title') {
				$search_elastic=[
				'should'=> [
		              'match'=>['title'=>$key_elastic_search ]
		            ],
		          ];
			}
 		}
	 elseif($stype == 'sourcetext'){
		        $qurl = $q;
		        $url_info = @parse_url($qurl);
				//print_r($url_info);die('pass');
		        if (isset($url_info['scheme']) and isset($url_info['host'])) {
		            $qurl = $url_info['scheme'] . '://' . $url_info['host'];
		        }
				// Tìm kiếm có 1 trong các từ.
				$search_elastic=[
				'should'=> [
		        'match'=>['sourcetext'=>$db_slave->dblikeescape($qurl) ]
		            	],
		         ];
		   	 }



		//tìm kiếm theo admin_id
		elseif ($stype == 'admin_id') {

			//tim tat ca cac admin_id có username=$db_slave->dblikeescape($qhtml) hoặc first_name=$db_slave->dblikeescape($qhtml)
	    	$db->sqlreset()
	        ->select('userid')
	        ->from (NV_USERS_GLOBALTABLE)
	        ->where ('username LIKE :q_username OR first_name LIKE :q_first_name');

		    $sth = $db->prepare($db->sql());
		    $sth->bindValue(':q_username', '%' . $db_slave->dblikeescape($qhtml) . '%', PDO::PARAM_STR);
			$sth->bindValue(':q_first_name', '%' . $db_slave->dblikeescape($qhtml) . '%', PDO::PARAM_STR);
		    $sth->execute();
		    $admin_id_search=array();
			//search elastic theo admin_id vừa tìm dc
			$match = array();
			while($admin_id_search=$sth->fetch(3))
				{
					$match[] = ['match'=>['admin_id'=>$admin_id_search[0]]];
				}
			$result = count($match);
			if($result==0)
			{
					$match[] = ['match'=>['admin_id'=>-1]];
			}
			//print_r($result);die('pass');
			//gop mang
			$search_elastic_user['filter']['or']=$match;
			$search_elastic=array_merge($search_elastic,$search_elastic_user);

		}

		//tìm kiếm tất cả
	 	else{
			$key_search=$db_slave->dblikeescape($q);
			$search_elastic=[
					'should'=> [
	              	'multi_match' => [
	                'query'=> $key_search,
	                'type'=> ['cross_fields'],
	                'fields'=> [ 'title',
	    						'bodyhtml','author'],
	                'minimum_should_match'=> ['50%']
	              ]
	            ]
            ];
			//tim tat ca cac admin_id có username=$db_slave->dblikeescape($qhtml) hoặc first_name=$db_slave->dblikeescape($qhtml)
	    	$db->sqlreset()
	        ->select('userid')
	        ->from (NV_USERS_GLOBALTABLE)
	        ->where ('username LIKE :q_username OR first_name LIKE :q_first_name');

		    $sth = $db->prepare($db->sql());
		    $sth->bindValue(':q_username', '%' . $db_slave->dblikeescape($qhtml) . '%', PDO::PARAM_STR);
			$sth->bindValue(':q_first_name', '%' . $db_slave->dblikeescape($qhtml) . '%', PDO::PARAM_STR);
		    $sth->execute();
		    $admin_id_search=array();
			//search elastic theo admin_id vừa tìm dc
			$match = array();
			while($admin_id_search=$sth->fetch(3))
				{
					$match[] = ['match'=>['admin_id'=>$admin_id_search[0]]];
				}
			$result = count($match);
			if($result>0)
			{
					$search_elastic_user['filter']['or']=$match;
					$search_elastic=array_merge($search_elastic,$search_elastic_user);
			}
		}

		//tìm kiếm theo catid
		if($catid!=0)
			{
				$search_elastic_catid=[
						'must'=> [
		              	'match'=>['catid'=>$catid ]
		            			],
		          			];
				if(!empty($q))
				{
					$search_elastic=array_merge($search_elastic,$search_elastic_catid);
				}
				else {
					$search_elastic=$search_elastic_catid;
				}

			}

		//tìm kiếm theo trạng thái
		if ($sstatus != -1)
			{
				$search_elastic_status=[
				'filter'=> [
		        'match'=>['status'=>$sstatus ]
		            		],
		          ];
				if(!empty($q))
				{
				 	$search_elastic=array_merge($search_elastic,$search_elastic_status);
				}
				else {
					$search_elastic=$search_elastic_status;
				}
			}
			$params['body']['query']['bool']=$search_elastic;
			$response = $client->search($params);