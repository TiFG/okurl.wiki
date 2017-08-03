```
package okurl;

import java.io.*;
import java.net.HttpURLConnection;
import java.net.URL;
import java.util.List;
import java.util.Map;

/**
 * ${DESCRIPTION}
 *
 * @author Ricky Fung
 */
public class URLConnectionDemo {

    public void run() throws IOException {
        URL url = new URL("http://localhost:8080/index.jsp");

        HttpURLConnection httpURLConnection = (HttpURLConnection) url.openConnection();

        // 设置是否向httpUrlConnection输出
        httpURLConnection.setDoOutput(true);
        httpURLConnection.setDoInput(true);
        httpURLConnection.setUseCaches(false);

        // 设置请求头
        httpURLConnection.setRequestProperty("Content-type", "application/x-java-serialized-object");
        // 设定请求的方法为"POST"，默认是GET
        httpURLConnection.setRequestMethod("POST");

        // 连接
        httpURLConnection.connect();

        // 设置请求体
        OutputStream out = httpURLConnection.getOutputStream();
        out.write("abc".getBytes());
        out.close();

        //解析响应结果
        InputStream in = httpURLConnection.getInputStream();
        // parse response Header
        Map<String,List<String>> respHeaders =  httpURLConnection.getHeaderFields();
        
        //...
        in.close();
    }
}
```