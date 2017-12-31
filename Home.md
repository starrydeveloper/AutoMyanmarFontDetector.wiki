Welcome to the AutoMyanmarFontDetector wiki!

### အသံုးျပဳပံု 


**`public static AutoMyanmarFontDetector mFontDetector;`**
	
  **`  @Override`**
    **`protected void onCreate(Bundle savedInstanceState)`**
    **`{`**
        **`super.onCreate(savedInstanceState);`**
        **`setContentView(R.layout.main);`**
		
		**`View layout = findViewById(R.id.layoutView);`**
		
		**`mFontDetector = new AutoMyanmarFontDetector(this,layout);`**
		
    **`}`**