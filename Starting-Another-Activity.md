# Ejecutar otras actividades


[Starting Another Activity](http://developer.android.com/intl/es/training/basics/firstapp/starting-activity.html)
[Intent](http://developer.android.com/intl/es/reference/android/content/Intent.html)

### Actividad principal:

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

Con **Intent** creamos la actividad
Con **putExtra** ponemos los parámetros a enviar a la actividad SecondaryActivity.

Con el método putExtra() asociadmos method takes the key name in the first parameter and the value in the second parameter.

Cuando se ejecute el método abrirDistributionGridView, por ejemplo a través de un botón, se creará el intent actividad SecondaryActivity, se definiran los parámetros a enviar y finalmente con startActivity(intent) se ejecutará la actividad.

### Actividad secundaria:

Lo primero que sucede al ejecutarse **SecondaryActivity** es invocar el método **onCreate(Bundle savedInstanceState)**