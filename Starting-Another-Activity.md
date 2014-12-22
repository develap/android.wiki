[Starting Another Activity](http://developer.android.com/intl/es/training/basics/firstapp/starting-activity.html)
[Intent](http://developer.android.com/intl/es/reference/android/content/Intent.html)

# Actividad principal:

Para simplificar, se han eliminado el método **onCreate(Bundle savedInstanceState)** de las Activity

`package is.example.activities;`

`public class MainActivity extends ActionBarActivity {`
    `public static final String EXTRA_MESSAGE = "is.example.activities.MESSAGE";`

    public void abrirDistributionGridView(View view) {
        Intent intent = new Intent(this, SecondaryActivity.class);
        intent.putExtra(EXTRA_MESSAGE, "My message!");
        startActivity(intent);
    }
`}`

# Actividad secundaria: