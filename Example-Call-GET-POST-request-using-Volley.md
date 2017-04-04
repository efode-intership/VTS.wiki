# URL
http://192.168.1.16/web_app/public/api/v1/validateUser
# Method
##POST

        HashMap<String,String> params = new HashMap<String,String>();
        params.put("email","tuan@gmail.com");
        params.put("password","123123");

        JsonObjectRequest req = new JsonObjectRequest("http://192.168.1.16/web_app/public/validateUser", new JSONObject(params),
                new Response.Listener<JSONObject>() {
                    @Override
                    public void onResponse(JSONObject response) {
                        try {
                            VolleyLog.v("Response:%n %s", response.toString(4));
                            Log.d("Response",response.toString());
                        } catch (JSONException e) {
                            e.printStackTrace();
                            Log.d("Response",e.getMessage());
                        }
                    }
                }, new Response.ErrorListener() {
            @Override
            public void onErrorResponse(VolleyError error) {
                VolleyLog.e("Error: ", error.getMessage());
                Log.d("Response",error.getMessage());
            }
        });

        // add the request object to the queue to be executed
       requestQueue.add(req);

##GET
        

# URL Params
None
# Data Params
       email=[String]
       password=[String]
# Success Response
       {"error":false,"content":"tuan@gmail.com","status_code":200}
# Error Response
       {"error":true,"content":null,"status_code":404}