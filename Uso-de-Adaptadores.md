## Siquiendo la documentación de Android:

A completar
> Un objeto **Adapter** actúa como un puente entre un **AdapterView** y los datos subyacentes para la **View**. El **Adapter** proporciona acceso a los elementos. El **Adapter** también es responsable de hacer un **View** para cada item.

> Un **AdapterView** es una vista cuyos hijos están determinados por un adaptador.

> Las clases típicas clases que usan adaptadores son  **ListView**, **GridView**, **Spinner** and **Gallery**. Estas clases ex 

> **ListView** : es una vista (View) que muestra elementos en forma de lista vertical.


https://github.com/codepath/android_guides/wiki/Using-an-ArrayAdapter-with-ListView

Si queremos poner dinámicamente información dentro nuestra View, tendremos que usar un Adapter.
Por ejemplo **ArrayAdapter** (que extiende a BaseAdapter).
ArrayAdapter tienes distintos constructores. Para el ejemplo usaremos un constructor que recibe un Array de Strings.
Luego, simplemente pasamos el adaptador a la View a través el método setAdapter(Adapter ), la vista nos motrará los elementos 

	String[] items = { "Milk", "Butter", "Yogurt", "Toothpaste", "Ice Cream" };
	ArrayAdapter<String> adapter = new ArrayAdapter<String>(this, android.R.layout.simple_list_item_1, items);
	GridView grid = (GridView) findViewById(R.id.grid);       
	grid.setAdapter(adapter);


La View podría ser de la siguiente manera, un simple **GridView** para mostrar una tabla con los elementos cargados con el adaptador.

Con la propiedad **numColumns="auto_fit"** se generan tantas columnas como puedan caber en la pantalla.

    <GridView xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:id="@+id/grid"
        android:columnWidth="90dp"
        android:numColumns="auto_fit"
        android:verticalSpacing="10dp"
        android:horizontalSpacing="10dp"
    />