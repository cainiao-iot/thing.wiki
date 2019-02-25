

# 开发准备
   由菜鸟的技术小二为用户创建产品，颁发产品秘钥。 即：productKey,productSercet;

## 设备注册
### 请求报文

​


### 响应报文


​
1
{
2
    "success":true,
3
    "errorCode":"XXX",
4
    "errorMsg":"XXX",
5
    "deviceSecret":"xxxxx"
6
}****
​


代码示例
​
1
public static void register(){
2
    String productKey="xxxxx";
3
    String productSecret = "xxxxx";
4
    String deviceName = "xxxx";
5
    long timestamp =System.currentTimeMillis();
6
    String hmacStr = String.format("productKey%stimestamp%d", productKey, timestamp);
7
    String sign = encryptHMAC("hmacsha1", hmacStr, productSecret);
8
    String url =  "http://11.167.26.162/iot/thing/register.do";//内部测试地址
9
    //String url = "http://http-preshiot.cainiao.com/iot/thing/register.do"; //外部预发测试地址
10
    Map<String, String> params = new HashMap();
11
    params.put("productKey", productKey);
12
    params.put("version", "1");
13
    params.put("timestamp", timestamp + "");
14
    params.put("signMethod", "hmacsha1");
15
    params.put("sign",sign);
16
    params.put("deviceName",deviceName);
17
    String bodyString = JSON.toJSONString(params);
18
    Map<String, String> headers = new HashMap();
19
    headers.put("Content-Type", "application/json; charset=UTF-8");
20
    HttpResult result = httpPost(url, headers, bodyString, "utf-8",30000, 30000);
21
    System.out.print(result.getContent());
22
}
23
​
24
/** 
25
     * HMAC加密 
26
     *  
27
     * @param key
28
     * @return 
29
     * @throws Exception 
30
     */
31
public static String encryptHMAC(String signMethod,String content, String key) throws Exception {
32
        SecretKey secretKey = new SecretKeySpec(key.getBytes(UTF8), signMethod);
33
        Mac mac = Mac.getInstance(secretKey.getAlgorithm());
34
        mac.init(secretKey);
35
        byte[] data = mac.doFinal(content.getBytes(UTF8));
36
        return CipherUtils.bytesToHexString(data);
37
    }
38
  
39
​
40
public static HttpResult httpPost(String url, Map<String, String> headers, String content,
41
                                      String encoding, int connectionTimeout, int readTimeoutMs) throws IOException {
42
        String encodedContent = content;
43
        HttpURLConnection conn = null;
44
        HttpResult var10;
45
        try {
46
            conn = (HttpURLConnection)(new URL(url)).openConnection();
47
            conn.setRequestMethod("POST");
48
            conn.setConnectTimeout(connectionTimeout);
49
            conn.setReadTimeout(readTimeoutMs);
50
            conn.setDoOutput(true);
51
            conn.setDoInput(true);
52
            setHeaders(conn, headers, encoding);
53
            conn.getOutputStream().write(encodedContent.getBytes(encoding));
54
            int respCode = conn.getResponseCode();
55
            String resp = null;
56
            if(200 == respCode) {
57
                resp =toString(conn.getInputStream(), encoding);
58
            } else {
59
                resp = toString(conn.getErrorStream(), encoding);
60
            }
61
            var10 = new HttpResult(respCode, resp);
62
        } catch (Exception e){
63
            throw new RuntimeException(e);
64
        }finally {
65
            if(null != conn) {
66
                conn.disconnect();
67
            }
68
​
69
        }
70
​
71
        return var10;
72
    }
73
public static class HttpResult {
74
        private final int code;
75
        private final String content;
76
​
77
        public HttpResult(int code, String content) {
78
            this.code = code;
79
            this.content = content;
80
        }
81
​
82
        public int getCode() {
83
            return this.code;
84
        }
85
​
86
        public String getContent() {
87
            return this.content;
88
        }
89
​
90
        public boolean success() {
91
            return 200 == this.code;
92
        }
93
    }
94
public static String toString(Reader reader) throws IOException {
95
        CharArrayWriter sw = new CharArrayWriter();
96
        copy(reader, sw);
97
        return sw.toString();
98
    }
99
public static long copy(Reader input, Writer output) throws IOException {
100
        char[] buffer = new char[4096];
101
        long count = 0L;
102
​
103
        int n;
104
        for (boolean var5 = false; (n = input.read(buffer)) >= 0; count += (long)n) {
105
            output.write(buffer, 0, n);
106
        }
107
​
108
        return count;
109
    }
110
public static String toString(InputStream input, String encoding) throws IOException {
111
            return null == encoding ? toString(new InputStreamReader(input)) : toString(
112
                new InputStreamReader(input, encoding));
113
 }
114
private static void setHeaders(HttpURLConnection conn, Map<String, String> headers, String encoding) {
115
        if(null != headers) {
116
            Iterator var3 = headers.entrySet().iterator();
117
​
118
            while(var3.hasNext()) {
119
                Entry<String, String> e = (Entry)var3.next();
120
                conn.addRequestProperty((String)e.getKey(), (String)e.getValue());
121
            }
122
        }
123
    }
​

事件上报
请求报文


​
1
{
2
 "productKey": "xxxxx",//产品key
3
 "deviceName": "xx",//设备名称
4
 "signMethod:"hmacsha1",//签名算法
5
 "sign":"xxxxxxxx",//签名
6
 "timestamp":1524448722000 //时间戳
7
 "version": "3",
8
 "time": 1524448722000,
9
 event:{
10
  "name":"on",
11
  "params":{
12
    "Power": "on",
13
    "WF": 23.6
14
     }
15
  }
16
}
​

响应报文


​
1
{
2
    "success":true,
3
    "errorCode":"XXX",
4
    "errorMsg":"XXX",
5
 
6
}
​


代码示例


​
public static String createDeviceSign(int version,String clientId, String productKey, long timestamp,String channelId,String channelSecret) throws Exception {
        Map<String, String> params = new HashMap<String, String>();
        params.put("productKey", productKey);
        params.put("deviceName",channelId);
        params.put("deviceId", clientId);
        params.put("timestamp", timestamp+"");
        String mySign = sign(params,channelSecret, "hmacsha1");
        return mySign;
    }
public static String sign(Map<String, String> params, String deviceSecret,String signMethod) throws Exception {
        //将参数Key按字典顺序排序
        String[] sortedKeys = params.keySet().toArray(new String[] {});
        Arrays.sort(sortedKeys);

        //生成规范化请求字符串
        StringBuilder canonicalizedQueryString = new StringBuilder();
        for (String key : sortedKeys) {
            if ("sign".equalsIgnoreCase(key)) {
                continue;
            }
            canonicalizedQueryString.append(key).append(params.get(key));
        }
        if ("MD5".equalsIgnoreCase(signMethod)) {
            String content = deviceSecret + canonicalizedQueryString.toString() + deviceSecret;
            return md5To32(content).toUpperCase();
        } else {
            try {
                String key = deviceSecret;
                return encryptHMAC(signMethod, canonicalizedQueryString.toString(), key);
            } catch (Exception e) {
                throw new RuntimeException(e);
            }
        }
    }
public static String md5To32(String content)throws Exception{
        MessageDigest md = MessageDigest.getInstance("MD5");
        md.update(content.getBytes(UTF8));
        byte b[] = md.digest();
        int i;
        StringBuffer buf = new StringBuffer("");
        for (int offset = 0; offset < b.length; offset++) {
            i = b[offset];
            if (i < 0) {
                i += 256;
            }
            if (i < 16) {
                buf.append("0");
            }
            buf.append(Integer.toHexString(i));
        }
        return new String(buf.toString().getBytes(UTF8), UTF8);
 }
1
public static String createDeviceSign(int version,String clientId, String productKey, long timestamp,String channelId,String channelSecret) throws Exception {
2
        Map<String, String> params = new HashMap<String, String>();
3
        params.put("productKey", productKey);
4
        params.put("deviceName",channelId);
5
        params.put("deviceId", clientId);
6
        params.put("timestamp", timestamp+"");
7
        String mySign = sign(params,channelSecret, "hmacsha1");
8
        return mySign;
9
    }
10
public static String sign(Map<String, String> params, String deviceSecret,String signMethod) throws Exception {
11
        //将参数Key按字典顺序排序
12
        String[] sortedKeys = params.keySet().toArray(new String[] {});
13
        Arrays.sort(sortedKeys);
14
​
15
        //生成规范化请求字符串
16
        StringBuilder canonicalizedQueryString = new StringBuilder();
17
        for (String key : sortedKeys) {
18
            if ("sign".equalsIgnoreCase(key)) {
19
                continue;
20
            }
21
            canonicalizedQueryString.append(key).append(params.get(key));
22
        }
23
        if ("MD5".equalsIgnoreCase(signMethod)) {
24
            String content = deviceSecret + canonicalizedQueryString.toString() + deviceSecret;
25
            return md5To32(content).toUpperCase();
26
        } else {
27
            try {
28
                String key = deviceSecret;
29
                return encryptHMAC(signMethod, canonicalizedQueryString.toString(), key);
30
            } catch (Exception e) {
31
                throw new RuntimeException(e);
32
            }
33
        }
34
    }
35
public static String md5To32(String content)throws Exception{
36
        MessageDigest md = MessageDigest.getInstance("MD5");
37
        md.update(content.getBytes(UTF8));
38
        byte b[] = md.digest();
39
        int i;
40
        StringBuffer buf = new StringBuffer("");
41
        for (int offset = 0; offset < b.length; offset++) {
42
            i = b[offset];
43
            if (i < 0) {
44
                i += 256;
45
            }
46
            if (i < 16) {
47
                buf.append("0");
48
            }
49
            buf.append(Integer.toHexString(i));
50
        }
51
        return new String(buf.toString().getBytes(UTF8), UTF8);
52
 }
​
