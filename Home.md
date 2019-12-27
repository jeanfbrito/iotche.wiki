Welcome to the iotche wiki!

Sending readings to the API:

http://localhost/api/readings/insert/<write_key>

Sample Data:
{
  "data": {
    "temperture": 123,
    "humidity": 123,
    "batery": 123,
    "timestamp": 1577422164
  }
}

If timestamp is on the payload, IoTche will save the reading using timestamps datetime. If not, will be used the actual time on the server.