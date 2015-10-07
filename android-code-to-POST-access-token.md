    private class FbLoginOrSignupTask extends AsyncTask<String, Void, Void> {
        AccessToken fbtoken;
        String fbid;
        String username;

        FbLoginOrSignupTask(AccessToken token, String id, String name) {
            // list all the parameters like in normal class define
            this.fbtoken = token;
            this.fbid = id;
            this.username = name;
        }

        protected Void doInBackground(String... params) {
            URL url;
            HttpURLConnection urlConnection = null;
            final String basicAuth = "Basic " + Base64.encodeToString("ddong:njtu-579".getBytes(), Base64.NO_WRAP);
            int timeout = 10000;
            JSONObject jobj;
            try {
                String json = "{'access_token':" + fbtoken.getToken() + "}";
                jobj = new JSONObject(json);
            }
            catch (JSONException e) {
                e.printStackTrace();
                return null;
            }

            try {
                Log.d(TAG,"HttpTask");
                url = new URL("http://10.133.30.142:8000/facebook-signup/");

                urlConnection = (HttpURLConnection) url
                        .openConnection();
                urlConnection.setDoOutput(true);
                //urlConnection.setDoInput(true);
                //urlConnection.setRequestProperty("Content-Type", "application/json");
                //urlConnection.setRequestProperty("Accept", "application/json");

                urlConnection.setRequestMethod("POST");
                //urlConnection.setRequestProperty("Content-length", jobj.toString().length());
                urlConnection.setUseCaches(false);
                //urlConnection.setAllowUserInteraction(false);
                urlConnection.setConnectTimeout(timeout);
                urlConnection.setReadTimeout(timeout);
                //urlConnection.setRequestProperty("enctype", "multipart/form-data");
                urlConnection.setRequestProperty("Content-Type","application/json");
                urlConnection.setRequestProperty("Accept", "application/json");

                //urlConnection.setRequestProperty("Authorization", basicAuth);
                //urlConnection.setRequestProperty("Authorization", "Token token="  + fbtoken);
                Log.d(TAG,"HttpTask post: " + jobj.toString());

                urlConnection.connect();
                OutputStream outputStream = urlConnection.getOutputStream();
                BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(outputStream, "UTF-8"));
                bw.write(jobj.toString());
                bw.close();
                outputStream.close();
                int status = urlConnection.getResponseCode();

                Log.d(TAG,"HttpTask connection response code: " + status);

            } catch (Exception e) {
                e.printStackTrace();
            } finally {
                try {
                    urlConnection.disconnect();
                } catch (Exception e) {
                    e.printStackTrace(); //If you want further info on failure...
                }
            }
            return null;
        }

        protected void onProgressUpdate(Void... progress) {
        }

        protected void onPostExecute(Void result) {
        }
    }