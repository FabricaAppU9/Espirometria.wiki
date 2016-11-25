Problema: Ícones do menu não eram carregados na Action Bar

Solução: Mudar a origem do atributo "showAsAction" no layout dos items do
menu. Deve ser importada o titulo "app" para o atributo showAsAction.

Exemplo:

    <menu xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto">
            <item 
                 android:id="@+id/actionSobre"
		 android:icon="@mipmap/ic_info_outline_white"
		 android:title="@string/btnSobre"
		 app:showAsAction="always"/>
    </menu>
