# Helper Script to Test Successful Publishing and Subscribing of MechOS Messages

In order to test that messages (such as sensor data and command data) are communicating properly over the MechOS network running on the AUV, the `protobuf_message_received_test.py` was developed as a helper script. This scripts allows to print out both standard (raw) mechos messages or deserialized protobuf messages defined by the Mechatronics ProtoFactory. 

# How it works
Before running this script, make sure that the master `mechoscore` node is running. To do this open a new terminal and run.

```python -m MechOS.mechoscore```

Next, start up the process' that are publishing data that you would like to test. Keep note of the publisher topic names that you would like to test receiving messages from. Also keep track if those topics are using protobufs for message encoding or just standard utf-8 bytes.

Once all the processes you want to test are running, go to `mechatronics-2019/Sub/Src/Helpers` to find the `protobuf_message_received_test.py` script. To use the scripts, you will pass in topic names as arguments at command line. 

Command:
```
python protobuf_message_received_test.py --reg_topics <list of topics communicating without protobufs> --proto_topics <list of topics communication with the Mechatronics defined protos>
```

Example:
In this example, I am running the AHRS.py script that publishes AHRS data over the topic "AHRS_DATA." Ahrs data is packaged with the Mechatronics ProtoFactory. I will also be testing another publisher, example_publisher.py, which just sends data in the 'utf-8' format and therefore does not need to be decoded. This will send over the topic "chatter."

Now with both scripts running, I can test if they are properly publishing message by running the protobuf_message_received_test script.

```
python protobuf_message_received_test.py --reg_topics chatter --proto_topics AHRS_DATA
```
