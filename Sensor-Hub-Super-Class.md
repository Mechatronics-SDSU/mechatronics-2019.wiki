# Sensor Hub Super Class Reference Guide
For the sensor data gathered on the AUV, a standardized data collection and distribution system was developed to simplify and organize sensor data acquisition. The entirety of the system is called the "Sensor Hub". Each sensor implemented on the AUV will be a component of the sensor hub and adhere to the sensor hub's communication protocol. Each sensor on board should be registered in the Mechatronics protocol buffer and ProtoFactory packages (check documentation of the protocol buffer system used to see what the supported sensor are and what data components they are comprised of).

# How the SensorHub Super Class is used
The SensorHub Super Class is used to provide a common organization structure for each sensor in terms of collecting the sensor data and publishing the sensor data to the MechOS network so that other systems running on the AUV can access the data in a common manner. There are four primary methods in SensorHub to perform all the necessary tasks with each sensor.

* A Constructor 
    * In the constructor, which should be overridden by the sensor class derived off of SensorHub), the communication path with the sensor should be established (e.g. define a serial object). Also a MechOS node and publisher should be initialized in the overridden constructor.
* Receiving Sensor Data
    * Since receiving data from components on the AUV can be different for certain sensors, this method should be overridden in a derived sensor class. In this method, the data should be gathered from the sensor and stored in the global data list variable in the order needed to be packaged by the ProtoFactory (please refer to the ProtoFactory documentation for more info).
* Publishing Sensor Data
    * After data has been received from a sensor (and possibly processed/filtered), it should be published over the MechOS network. Note that this function should NOT be overridden because the SensorHub super class will take what is stored in data, automatically package it up using the ProtoFactory, and publish it over the mechOS network.
* Run
    * Since data should be gathered from each sensor continuously at some given rate, and distributed to other running systems, a run function should be implemented. The run method is a continuous running process in the sensor's script that simply calls to receive sensor data, possibly process it, and lastly publishes it.

# SensorHub Class Reference

> __init__(self)
```
        The constructor for sensor nodes should be overriden. In the constructor,
        a MechOS node should be defined to emit the sensor data. Also connections
        (such as serial) should be established with the physical sensors.

        Global (parent values) should be initialized.
            type: The type of data that will be sent. Check protobuf for type
                    name.
            data: array that stores sensor output
            publisher: A MechOS publisher object to be overriden in class. This
                        publisher should emit the sensor data.

        Parameters:
            N/A
        Returns:
            N/A
```

> receive_sensor_data(self)
```
        This method should be overriden. This method is used to collect the sensor
        data from the system (ex: Use Serial communication to collect IMU data).
        The data should be collected and stored in the global data variable.

        Parameters:
            N/A
        Returns:
            N/A
```

> publish_data(self)
```
        This method should NOT be overriden. This method takes the sensor data
        stored in the global "data" attribute, packages it with the standard
        protobuf message protocol defined, and publishes the data the the MechOS
        system.

        Parameters:
            N/A

        Returns:
            True: If data was published successfully
            False: Otherwise
```
> run(self)
```
        This method should be overriden. The goal of this method is to run as
        a single process in a script. This method should continually collect sensor
        data from the system and pubhish it to the MechOS system. If any errors
        are encounter, they should be logged.

        Parameters:
            N/A

        Returns:
            N/A
```