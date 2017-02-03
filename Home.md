**How to use**

You can load library in constructor or function in 

$this->load->library("lib_generate_data_json");

1.Call data in Table<br/>
**Example.**
$this->lib_generate_data_json->GenerateTablesDataToTypeJson("mytable");

2.Create manual Query <br/>
**Example.**
$sql="SELECT fields1,fields2,fields3 FROM mytable";

$this->lib_generate_data_json->GenerateQueryDBToTypeJson($sql);

3.You can set Page number in method.<br/>
**Example.**
$this->lib_generate_data_json->SetPerPage($number_set);<br/>
$this->lib_generate_data_json->GenerateTablesDataToTypeJson("mytable");




