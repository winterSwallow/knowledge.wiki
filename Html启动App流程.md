一、定义Activity解析协议
===

```
    <activity android:name=".LauncherActivity">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>

        <intent-filter>
            <action android:name="android.intent.action.VIEW" />
            <category android:name="android.intent.category.DEFAULT" />
            <category android:name="android.intent.category.BROWSABLE" />
            <data
                android:scheme="app"/>
                <!-- 属性说明详见：https://developer.android.google.cn/guide/topics/manifest/data-element -->
        </intent-filter>
    </activity>
```
    
二、编写Html代码
===

```
    <html>
        <head>
            <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
            <title>MyTest</title>
        </head>
        <body>
        <a href="app://?param=HelloWorld&info=你好">启动App</a>
        </body>
    </html>
```

三、获取Activity参数
===
  ## 3.1 浏览器访问网页

```
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_launcher);
        Uri uri = getIntent().getData();
        if (uri != null) {
            StringBuilder builder=new StringBuilder();
            builder.append("scheme=");
            builder.append(uri.getScheme());
            builder.append(" host=");
            builder.append(uri.getHost());
            builder.append(" param=");
            builder.append(uri.getQueryParameter("param"));
            Log.d("tag",builder.toString());
        }
    }
```
  ## 3.1 webview访问网页

```
    webView.setWebViewClient(new WebViewClient(){
        @Override
        public boolean shouldOverrideUrlLoading(WebView view, String url) {
            Uri uri=Uri.parse(url);
                if(uri.getScheme().equals("app")){
                    String param=uri.getQueryParameter("param");
                    String info=uri.getQueryParameter("info");
                }else{
                    view.loadUrl(url);
                }
            return true;
        }
    });
```