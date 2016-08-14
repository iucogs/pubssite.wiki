**add_collection(request)**

request_method = 'POST' , route_name= 'add_collection', route= '/collection/add/new'

INPUT: json_body ( request.json_body)

ACTION: inserts a new collection record into collection table

OUTPUT: returns "success" id successful

json_format example : {"collection_name": "testColl3" , "user_id": 0, "submitter": "test", "owner": "raks"}