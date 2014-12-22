[Starting Another Activity](http://developer.android.com/intl/es/training/basics/firstapp/starting-activity.html)
[Intent](http://developer.android.com/intl/es/reference/android/content/Intent.html)


`public static final String EXTRA_MESSAGE = "com.example.desarrollo.adapter.MESSAGE";`

`public class MainActivity extends ActionBarActivity {`

`Intent intent = new Intent(this, DistribucionGridViewActivity.class);``
        `/* public Intent putExtra (String name, String value)``
         `* Add extended data to the intent. The name must include a package prefix, for example the``
         `* app com.android.contacts would use names like "com.android.contacts.ShowAll".``
         `*/``
        `intent.putExtra(EXTRA_MESSAGE, "Mi mensaje!");``
        `startActivity(intent);``
`}`