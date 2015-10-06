    private class HttpGetTask extends AsyncTask<String, Void, Void> {
        AccessToken fbtoken;
        String fbid;
        String username;

        HttpGetTask(AccessToken token, String id, String name) {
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

             try {
                 Log.d(TAG,"HttpTask");
                 url = new URL("http://10.133.30.142:8000/sharemanager/");

                 urlConnection = (HttpURLConnection) url
                         .openConnection();
                 //urlConnection.setDoOutput(true);
                 //urlConnection.setDoInput(true);
                 //urlConnection.setRequestProperty("Content-Type", "application/json");
                 //urlConnection.setRequestProperty("Accept", "application/json");

                 urlConnection.setRequestMethod("GET");
                 urlConnection.setRequestProperty("Content-length", "0");
                 urlConnection.setUseCaches(false);
                 urlConnection.setAllowUserInteraction(false);
                 urlConnection.setConnectTimeout(timeout);
                 urlConnection.setReadTimeout(timeout);
                 //urlConnection.setRequestProperty("Authorization", basicAuth);

                 urlConnection.connect();

                 int status = urlConnection.getResponseCode();

                 Log.d(TAG,"HttpTask connection response code: " + status);

                  switch (status) {
                    case 200:
                    case 201:
                        BufferedReader br = new BufferedReader(new InputStreamReader(urlConnection.getInputStream()));
                        StringBuilder sb = new StringBuilder();
                        String line;
                        while ((line = br.readLine()) != null) {
                            sb.append(line+"\n");
                        }
                        br.close();
                        Log.d(TAG, sb.toString());
                  }

                 //Write
              //  OutputStream outputStream = urlConnection.getOutputStream();
              //  BufferedWriter writer = new BufferedWriter(new OutputStreamWriter(outputStream, "UTF-8"));
              //  writer.write(data);
              //  writer.close();
              //  outputStream.close();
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

    private class HttpPostTask extends AsyncTask<String, Void, Void> {
        AccessToken fbtoken;
        String fbid;
        String username;

        HttpPostTask(AccessToken token, String id, String name) {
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
                String json = "{'datauuid':'de305d54-75b4-431b-adb2-eb6b9e546016' ," +
                                "'owneruuid':'de305d54-75b4-431b-adb2-eb6b9e546017'," +
                                "'sharetouuid':'de305d54-75b4-431b-adb2-eb6b9e546018'," +
                                "'sharetoemail':'ddong@gmail.com'," +
                                "'data':'http://10.133.30.142:8000/sharemanager/Mailpiece.pdf'," +
                                "'expire':'2018-03-02T00:00:00Z'}";
                jobj = new JSONObject(json);
            }
            catch (JSONException e) {
                e.printStackTrace();
                return null;
            }

            try {
                Log.d(TAG,"HttpTask");
                url = new URL("http://10.133.30.142:8000/sharemanager/");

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
                urlConnection.setRequestProperty("Content-Type","application/json");
                urlConnection.setRequestProperty("Accept", "application/json");
                urlConnection.setRequestProperty("Authorization", basicAuth);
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