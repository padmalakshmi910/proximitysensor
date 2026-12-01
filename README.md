# Ex.No:5 Develop a simple application for proximity sensor using Sensor Manager in android studio.

## AIM:

To develop a sensor application for proximity sensor using sensor manager in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Giraffe)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as proximitysensor and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display process of proximitysensor in android mobile devices.

Step 7: Save and run the application.

## PROGRAM:

Program to print the process of proximitysensor in android mobile devices”.
Developed by: G.Padma Lakshmi
Registeration Number : 212225230206

# activity_main.xml

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp"
    android:background="#101426">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="TOUCHLESS ALARM"
        android:textColor="#FFFFFF"
        android:textSize="25sp"
        android:textStyle="bold"
        android:layout_marginBottom="35dp"/>

    <TextView
        android:id="@+id/tvClock"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="07:00 AM"
        android:textColor="#A78BFA"
        android:textSize="48sp"
        android:textStyle="bold"/>

    <TextView
        android:id="@+id/tvAlarm"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Alarm not set"
        android:textColor="#FFFFFF"
        android:textSize="17sp"
        android:layout_marginTop="15dp"
        android:layout_marginBottom="35dp"/>

    <Button
        android:id="@+id/btnSetAlarm"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="SET ALARM"/>

    <Button
        android:id="@+id/btnStartAlarm"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="START ALARM"
        android:layout_marginTop="12dp"/>

    <TextView
        android:id="@+id/tvSensor"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Proximity Sensor: Waiting..."
        android:textColor="#4ADE80"
        android:textSize="18sp"
        android:gravity="center"
        android:padding="20dp"
        android:layout_marginTop="25dp"/>

    <TextView
        android:id="@+id/tvInstruction"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Wave your hand near the phone to control the alarm."
        android:textColor="#D1D5DB"
        android:textSize="15sp"
        android:gravity="center"
        android:padding="12dp"/>

</LinearLayout>

```

# MainActivity.java

```
package com.example.touchlessalarm;

import android.app.TimePickerDialog;
import android.media.Ringtone;
import android.media.RingtoneManager;
import android.net.Uri;
import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.os.Bundle;
import android.os.Handler;
import android.widget.Button;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

import java.text.SimpleDateFormat;
import java.util.Calendar;
import java.util.Date;
import java.util.Locale;

public class MainActivity extends AppCompatActivity
        implements SensorEventListener {

    TextView tvClock, tvAlarm, tvSensor;
    Button btnSetAlarm, btnStartAlarm;

    SensorManager sensorManager;
    Sensor proximitySensor;

    Ringtone ringtone;
    Handler handler = new Handler();

    int alarmHour = -1;
    int alarmMinute = -1;

    boolean alarmArmed = false;
    boolean alarmTriggered = false;
    boolean wasNear = false;
    boolean snoozed = false;

    long alarmTimeMillis;
    long lastWaveTime = 0;

    Runnable clockRunnable;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvClock = findViewById(R.id.tvClock);
        tvAlarm = findViewById(R.id.tvAlarm);
        tvSensor = findViewById(R.id.tvSensor);

        btnSetAlarm = findViewById(R.id.btnSetAlarm);
        btnStartAlarm = findViewById(R.id.btnStartAlarm);

        sensorManager = (SensorManager)
                getSystemService(SENSOR_SERVICE);

        if (sensorManager != null) {
            proximitySensor = sensorManager.getDefaultSensor(
                    Sensor.TYPE_PROXIMITY);
        }

        if (proximitySensor == null) {
            tvSensor.setText("Proximity sensor not available");
        } else {
            tvSensor.setText("Proximity Sensor: Ready");
        }

        btnSetAlarm.setOnClickListener(v -> setAlarm());

        btnStartAlarm.setOnClickListener(v -> startAlarm());

        startClock();
    }

    private void setAlarm() {

        Calendar now = Calendar.getInstance();

        int hour = now.get(Calendar.HOUR_OF_DAY);
        int minute = now.get(Calendar.MINUTE);

        TimePickerDialog dialog = new TimePickerDialog(
                this,
                (view, selectedHour, selectedMinute) -> {

                    alarmHour = selectedHour;
                    alarmMinute = selectedMinute;

                    Calendar alarm = Calendar.getInstance();

                    alarm.set(Calendar.HOUR_OF_DAY, alarmHour);
                    alarm.set(Calendar.MINUTE, alarmMinute);
                    alarm.set(Calendar.SECOND, 0);
                    alarm.set(Calendar.MILLISECOND, 0);

                    if (alarm.getTimeInMillis() <=
                            System.currentTimeMillis()) {
                        alarm.add(Calendar.DAY_OF_MONTH, 1);
                    }

                    alarmTimeMillis = alarm.getTimeInMillis();

                    tvAlarm.setText(String.format(
                            Locale.getDefault(),
                            "Alarm set for %02d:%02d",
                            alarmHour,
                            alarmMinute
                    ));

                    Toast.makeText(this,
                            "Alarm time selected",
                            Toast.LENGTH_SHORT).show();

                },
                hour,
                minute,
                false
        );

        dialog.show();
    }

    private void startAlarm() {

        if (alarmHour == -1) {
            Toast.makeText(this,
                    "Please set an alarm first",
                    Toast.LENGTH_SHORT).show();
            return;
        }

        alarmArmed = true;
        alarmTriggered = false;
        snoozed = false;

        tvAlarm.setText("Alarm is active");

        Toast.makeText(this,
                "Alarm activated!",
                Toast.LENGTH_SHORT).show();
    }

    private void startRinging() {

        try {
            Uri alarmUri = RingtoneManager.getDefaultUri(
                    RingtoneManager.TYPE_ALARM);

            if (alarmUri == null) {
                alarmUri = RingtoneManager.getDefaultUri(
                        RingtoneManager.TYPE_NOTIFICATION);
            }

            if (ringtone == null) {
                ringtone = RingtoneManager.getRingtone(
                        this, alarmUri);
            }

            if (ringtone != null && !ringtone.isPlaying()) {
                ringtone.play();
            }

            tvAlarm.setText("ALARM RINGING!");

        } catch (Exception e) {
            Toast.makeText(this,
                    "Unable to play alarm sound",
                    Toast.LENGTH_SHORT).show();
        }
    }

    private void stopRinging() {

        if (ringtone != null && ringtone.isPlaying()) {
            ringtone.stop();
        }
    }

    private void handleWave() {

        if (!alarmTriggered) {
            return;
        }

        stopRinging();

        if (!snoozed) {

            snoozed = true;
            alarmTimeMillis =
                    System.currentTimeMillis() + (5 * 60 * 1000);

            alarmTriggered = false;

            tvAlarm.setText("Snoozed for 5 minutes");

            Toast.makeText(this,
                    "Alarm snoozed for 5 minutes",
                    Toast.LENGTH_SHORT).show();

        } else {

            alarmArmed = false;
            alarmTriggered = false;

            tvAlarm.setText("Alarm dismissed");

            Toast.makeText(this,
                    "Alarm dismissed successfully!",
                    Toast.LENGTH_SHORT).show();
        }
    }

    private void startClock() {

        clockRunnable = new Runnable() {
            @Override
            public void run() {

                String time = new SimpleDateFormat(
                        "hh:mm:ss a",
                        Locale.getDefault()
                ).format(new Date());

                tvClock.setText(time);

                if (alarmArmed &&
                        !alarmTriggered &&
                        System.currentTimeMillis() >= alarmTimeMillis) {

                    alarmTriggered = true;
                    startRinging();
                }

                handler.postDelayed(this, 1000);
            }
        };

        handler.post(clockRunnable);
    }

    @Override
    protected void onResume() {
        super.onResume();

        if (proximitySensor != null) {
            sensorManager.registerListener(
                    this,
                    proximitySensor,
                    SensorManager.SENSOR_DELAY_NORMAL
            );
        }
    }

    @Override
    protected void onPause() {
        super.onPause();

        if (sensorManager != null) {
            sensorManager.unregisterListener(this);
        }
    }

    @Override
    public void onSensorChanged(SensorEvent event) {

        if (event.sensor.getType() ==
                Sensor.TYPE_PROXIMITY) {

            float distance = event.values[0];

            float maxRange =
                    proximitySensor.getMaximumRange();

            if (distance < maxRange) {

                wasNear = true;

                tvSensor.setText("Sensor Status: NEAR");

            } else {

                tvSensor.setText("Sensor Status: FAR");

                if (wasNear) {

                    long currentTime =
                            System.currentTimeMillis();

                    if (currentTime - lastWaveTime > 1000) {

                        lastWaveTime = currentTime;
                        handleWave();
                    }

                    wasNear = false;
                }
            }
        }
    }

    @Override
    public void onAccuracyChanged(
            Sensor sensor, int accuracy) {
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();

        handler.removeCallbacks(clockRunnable);
        stopRinging();
    }
}
```

## OUTPUT

### NEAR

<img width="720" height="1604" alt="WhatsApp Image 2026-12-01 at 10 01 38 AM" src="https://github.com/user-attachments/assets/7ec176e6-6392-4251-82d3-d027a4181a63" />

### FAR

<img width="720" height="1604" alt="image" src="https://github.com/user-attachments/assets/ecf9db30-df4d-40b7-ba0a-dc3f2972c5a6" />

## RESULT

Thus a Simple Android Application to display the details of proximity sensor using sensor manager in Android Studio is developed and executed successfully.
