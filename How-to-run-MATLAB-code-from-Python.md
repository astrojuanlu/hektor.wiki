This requires adding custom functions to the MATLAB `PATH`, therefore it seems easier to connect Python to an existing MATLAB session:

https://www.mathworks.com/help/matlab/matlab_external/connect-python-to-running-matlab-session.html

From MATLAB:

```matlab
>> matlab.engine.shareEngine 
```

And then from Python:

```python
>>> import matlab.engine
>>> eng = matlab.engine.connect_matlab()
>>> eng
<matlab.engine.matlabengine.MatlabEngine object at 0x7f38e85de690>
>>> eng.akiles2d.potential.parabolic.phi
<matlab.engine.matlabengine.MatlabFunc object at 0x7f38e836f990>
>>> eng.akiles2d.potential.parabolic.phi(0.0, 0.0, 0.0)
nan
```

Beware of data types!

```python
>>> eng.akiles2d.potential.parabolic.phi(0, 0, 0)
0
```