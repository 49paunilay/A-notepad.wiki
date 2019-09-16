Hi here we will create the .xml file

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity"
    android:orientation="vertical"
    android:weightSum="10"
    android:paddingTop="20dp"
    android:paddingBottom="20dp"
    android:paddingRight="20dp"
    android:paddingLeft="20dp">


    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="9"
        android:orientation="vertical">

        <EditText
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:inputType="textMultiLine"
            android:scrollbars="vertical"
            android:id="@+id/text"
            android:gravity="top">

        </EditText>

    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1">

        <Button
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="NEW"
            android:layout_weight="1"
            android:id="@+id/newButton"
            android:onClick="buttonAction"/>
        <Button
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="SAVE"
            android:layout_weight="1"
            android:id="@+id/saveButton"
            android:onClick="buttonAction"/>
        <Button
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="OPEN"
        android:layout_weight="1"
        android:id="@+id/openButton"
        android:onClick="buttonAction"/>


    </LinearLayout>





</LinearLayout>







 # Main activity.java

package com.example.notepad;

import androidx.appcompat.app.AlertDialog;
import androidx.appcompat.app.AppCompatActivity;

import android.content.DialogInterface;
import android.os.Bundle;
import android.view.Display;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;


import java.io.FileOutputStream;
import java.io.FileInputStream;

public class MainActivity extends AppCompatActivity {
    Button newButton,saveButton,openButton;
    EditText text;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        newButton=(Button)findViewById(R.id.newButton);
        saveButton=(Button)findViewById(R.id.saveButton);
        openButton=(Button)findViewById(R.id.openButton);
        text=(EditText)findViewById(R.id.text);
    }

    public void buttonAction(View view) {
        final EditText filename=new EditText(this);
        AlertDialog.Builder ad=new AlertDialog.Builder(this);
        ad.setView(filename);

        if(view.getId()==R.id.saveButton){
            ad.setMessage(" save file");

            ad.setPositiveButton("save", new DialogInterface.OnClickListener() {
                @Override
                public void onClick(DialogInterface dialog, int which) {
                    try {
                        FileOutputStream fout = openFileOutput(filename.getText().toString() + ".txt", MODE_PRIVATE);
                        fout.write(text.getText().toString().getBytes());
                    }
                    catch (Exception e){
                        Toast.makeText(getApplicationContext(),"ERROR OCCURED :"+e,Toast.LENGTH_LONG).show();
                    }
                }
            });
            ad.show();
        }
        if(view.getId()==R.id.openButton){
            ad.setMessage("OPEN FILE");

            ad.setPositiveButton("OPEN", new DialogInterface.OnClickListener() {
                @Override
                public void onClick(DialogInterface dialog, int which) {
                    int c;
                    text.setText("");
                    try {
                        FileInputStream fin = openFileInput(filename.getText().toString()+ ".txt");
                        while ((c =fin.read())!=-1)
                        {
                            text.setText(text.getText().toString()+ Character.toString((char)c));
                        }
                    }
                    catch (Exception e){
                        Toast.makeText(getApplicationContext(),"Error Occured" +e , Toast.LENGTH_LONG).show();
                    }
                }
            });
            ad.setNegativeButton("cancel", new DialogInterface.OnClickListener() {
                @Override
                public void onClick(DialogInterface dialog, int which) {
                    dialog.cancel();
                }
            });
            ad.show();
        }
        if(view.getId()==R.id.newButton){
            text.setText("");
        }

    }
}





Please ignore the red lines
