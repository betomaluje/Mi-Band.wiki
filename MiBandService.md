This page explains how to use the pre defined MiBandService that comes with the library and listen to changes in your custom activity/fragment/service

# Usage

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