This is a class definition file in our ecosystem which has the preliminary data handling, this code was heavily adopted and is modified with the aid of the previous droneRC code that was present in the authors pool of scripts.

For this script, the inputs are as follows

readDD(fileName, Fs)

readDD is a function class written to process data as GPU arrays

_Make: Drone Manufaturer_

_Model: Drone Model_

_Fs: Sampling rate provided from documentation_

_Index: Sample Index number Recorded from Sample_

_NumSamples: Total samples recorded_

_ScaleFactor: Amplitude Scaling factor due to point conversions_

_Duration: NumSamples/Fs_

_RawData: The data captured from the front end_

_CroppedData: Time Applied Cropped Data to avoid Memory Issues_

Usage: declare fileName = 'path/to/file/filename/file'

foo = readDD(fileName, Fs);

foo

plotting of Raw and Cropped data can be directly called from the varialbe like the one given below<>
plot(foo.RawData)

plot(foo.CroppedData)

Apart from this I have added 1 single sample of the signal which is around 7MB and has data in it's description