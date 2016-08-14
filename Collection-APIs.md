**add_collection(request)**

request_method = 'POST' , route_name= 'add_collection', route= '/collection/add/new'

INPUT: json_body ( request.json_body)

ACTION: inserts a new collection record into collection table

OUTPUT: returns "success" if successful

json_format example : {"collection_name": "testColl3" , "user_id": 0, "submitter": "test", "owner": "raks"}


**add_citation_to_collection(request)**

request_method = 'PUT' , route_name= 'add_citation_to_collection', route= '/collection/add/existing'

INPUT: json_body ( request.json_body)

ACTION: adds new citations in an existing collection by updating the member_of_collections table. 

OUTPUT: returns "success" if successful

json_format example : {"coll_id" : 23 , "cit_ids": [65, 76]}