This page explains how to use the pre defined MiBandService that comes with the library and listen to changes in your custom activity/fragment/service.

As an alternative you can check the [source](https://github.com/betomaluje/Mi-Band/blob/master/MiBand/app/src/main/java/com/betomaluje/miband/MiBandService.java) to see how to create one of your own.

#Usage
1. Register a `BroadcastReceiver` to listen to Mi Band actions

        private BroadcastReceiver bluetoothStatusReceiver = new BroadcastReceiver() {
            @Override
            public void onReceive(Context context, Intent intent) {
                Bundle b = intent.getExtras();
                String action = b.getString("type");

                if (action.equals(NotificationConstants.MI_BAND_CONNECT)) {
                    // Mi Band connected, we could enable different buttons
                    //mySendCommandButton.setEnable(true);
                } else if (action.equals(NotificationConstants.MI_BAND_DISCONNECT)) {
                    // Mi Band disconnected

                    //we get an extra int showing the error code
                    int errorCode = b.getInt("errorCode");

                    if (errorCode == NotificationConstants.BLUETOOTH_OFF) {
                        //Bluetooth is off. We start a new activity for result to turn it on.
                        //BT_REQUEST_CODE is just an int to listen in onActivityResult callback
                        Log.d(TAG, "turn on Bluetooth");
                        startActivityForResult(new Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE), BT_REQUEST_CODE, null);
                    } else {
                        //Mi Band was disconnected. We could enable again the connect button or something
                        //disableConnectButton();
                    }
                } else if (action.equals(NotificationConstants.MI_BAND_BATTERY)) {
                    //we get the battery information from Mi Band
                    BatteryInfo batteryInfo = b.getParcelable("battery");
                    textView_status.setText(batteryInfo.toString());
                }
            }
        };

2. In `onPause` and `onResume` you should register this `BroadcastReceiver`

        @Override
        protected void onPause() {
            super.onPause();
            LocalBroadcastManager.getInstance(MainActivity.this).unregisterReceiver(bluetoothStatusReceiver);
        }
    
        @Override
        protected void onResume() {
            super.onResume();
            //we are listening from the mi band service with the IntentFilter NotificationConstants.ACTION_MIBAND_SERVICE
            LocalBroadcastManager.getInstance(MainActivity.this).registerReceiver(bluetoothStatusReceiver, new IntentFilter(NotificationConstants.ACTION_MIBAND_SERVICE));
        }

3. Then you're ready to connect to Mi Band

        MiBand.initService(MainActivity.this);

And to disconnect

        MiBand.disconnect();

As simple as that! 

##Actions
Here are some of the action you can perform on the Mi Band. Every Action that expects a callback will perform a callback on your BroadcastReceiver defined above. Please use the wrapper class `MiBandWrapper` to send local broadcasts between `MiBandService` and your Activity.

**Don't forget to put the HashMap params with those keys!**

1. Custom vibration

        HashMap<String, Integer> params = new HashMap<String, Integer>();
        params.put(NotificationConstants.KEY_TIMES, 3);
        params.put(NotificationConstants.KEY_ON_TIME, 250);
        params.put(NotificationConstants.KEY_PAUSE_TIME, 250);

        MiBand.sendAction(MiBandWrapper.ACTION_VIBRATE_CUSTOM, params);

2. Battery Info (Callback on the BroadcastReceiver)

        MiBand.sendAction(MiBandWrapper.ACTION_BATTERY);

3. LED lights

        HashMap<String, Integer> params = new HashMap<String, Integer>();
        //here rgb is an int value from ColorPickerDialog
        params.put(NotificationConstants.KEY_COLOR, rgb);
        MiBand.sendAction(MiBandWrapper.ACTION_LIGHTS, params);

4. Notify (LED & Vibration)

        HashMap<String, Integer> params = new HashMap<String, Integer>();
        //here rgb is an int value from ColorPickerDialog
        params.put(NotificationConstants.KEY_COLOR, rgb);
        params.put(NotificationConstants.KEY_PAUSE_TIME, 500);
        MiBand.sendAction(MiBandWrapper.ACTION_NOTIFY, params);

5. Start Syncing

        MiBand.sendAction(MiBandWrapper.ACTION_START_SYNC);