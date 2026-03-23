🚀 Setup Guide :

1. Install ESPHome
Install ESPHome via Home Assistant or use the CLI:
pip install esphome

3. Create a New Device
In ESPHome, click "New Device"
Select ESP32
Paste the configuration above

4. Update Credentials

Replace:
```
YOUR_WIFI_SSID
YOUR_WIFI_PASSWORD
YOUR_API_KEY_HERE
YOUR_OTA_PASSWORD_HERE
```
5. Generate Encryption Key (Optional but Recommended)

Run:

esphome config your_file.yaml

Or use Home Assistant auto-generated key.

6. Upload Firmware
First flash via USB
Then OTA updates will work automatically

7. Add to Home Assistant
Device should appear automatically via ESPHome integration
Motion sensor will show as:
binary_sensor.pir_motion

⚡ How It Works
PIR sensor detects motion → GPIO goes HIGH
ESPHome reports it instantly
After 5 seconds of no motion, it resets to OFF

🔧 Customization Ideas
Change delay:
filters:
  - delayed_off: 30s
Add LED indicator
Trigger automations (lights, alarms, notifications)
Battery-powered version with deep sleep

🛡️ Security Notes
Always use:
Strong OTA password
API encryption key

Never commit real credentials to GitHub
📜 License

MIT — feel free to modify and reuse.



