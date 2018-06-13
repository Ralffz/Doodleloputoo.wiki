        mainMenuButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                if (mUiListener != null)
                    mUiListener.onMainMenu();
            }
        });
UIlistener ehk User Interface listener, see kontrollib kasutajaliidest, näiteks kui vajutad kuskile ekraanil saab see teada ja täidab käsku kui on vaja.(Selle õppimiseks läks mul umbes 2 nädalat).
____________________________________________________________________________________________________________________________

 mSensorManager = (SensorManager) getSystemService(Context.SENSOR_SERVICE);
        mSensor = mSensorManager.getDefaultSensor(Sensor.TYPE_ROTATION_VECTOR);
SensorManager, ehk kontrollib sensoreid, kuna selles mängus kasutad liikumiseks külgede peale telefoni kallutamist, siis meil on vaja sensorid mängu tuua :100: 
____________________________________________________________________________________________________________________________
