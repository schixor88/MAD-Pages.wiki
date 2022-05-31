# Intent
Basic code snippets for everyone!

## Intent

### Simple intent

```java
//create new intent
Intent intent = new Intent(MainActivity.this,LoginActivity.class);

//start the intent
startActivity(intent);
````

### With extra
```java
//create new intent
Intent intent = new Intent(MainActivity.this,LoginActivity.class);
//extra
intent.putExtra("CODE","001");
intent.putExtra("ID",123);
intent.putExtra("isAdult",false);
//start the intent
startActivity(intent);
````

### With bundle
```java
//create new intent
Intent intent = new Intent(MainActivity.this, LoginActivity.class);
//bundle
Bundle bundle = new Bundle();
bundle.putString("CODE","001");
bundle.putInt("ID",1);
//
intent.putExtra(bundle);
//
startActivity(intent);
```




