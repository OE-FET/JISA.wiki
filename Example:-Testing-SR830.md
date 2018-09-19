# Example: Testing SR830
Here's some example code for a short experiment that I ran to test how accurately my lock-in amplifier could lock on to different frequencies.

The lock-in was set up so that the output of its internal oscillator was connected to the lock-in input and the lock-in was told to be in internal referencing mode (ie use the internal oscillator as reference). In effect, this meant the lock-in would be locking on to itself.

## The code, just the code
```Java
LockIn lock = new SR830(new GPIBAddress(0,30));  
lock.setRefMode(LockIn.RefMode.INTERNAL)         
                                                 
ResultList results = new ResultList("Frequency","Set Amplitude","Measured Amplitude","Error");
results.setUnits("Hz","V","V","%");

plot = PlotWindow.create("Results",results, 0, 3);    
                                                 
for (double f = 0.1; f <= 10; f += 0.1) {        
                                                 
  lock.setTimeConstant(3.0/f)                    
  lock.setOscFrequency(f);                      
                                                 
  lock.waitForStableLock();                     
                                               
  double ref = lock.getRefAmplitude();          
  double mes = lock.getLockedAmplitude();       
                                                
  results.addData(                              
    lock.getFrequency(),                         
    ref,                                         
    mes,                                         
    100 * (Math.abs(ref - mes) / Math.max(ref,mes)) 
  );                                             
                                                 
}                                                
                                                 
results.output("SR830Errors.csv");
```

## The code with commentary
```Java
LockIn lock = new SR830(new GPIBAddress(0,30));  // The lock-in was connected via GPIB
lock.setRefMode(LockIn.RefMode.INTERNAL)         // Tells the lock-in to use internal referencing
                                                 //
ResultList results = new ResultList(             // Create result list to store results
  "Frequency",                                   // Column 0 is for frequency
  "Set Amplitude",                               // Column 1 is for oscillator amplitude
  "Measured Amplitude",                          // Column 2 is for locked-on amplitude
  "Error"                                        // Column 3 is for percentage error
);                                               //
                                                 //
results.setUnits(                                // Set the units of each column
  "Hz",                                          //
  "V",                                           //
  "V",                                           //
  "%"                                            //
);                                               //
                                                 //
PlotWindow plot = PlotWindow.create(             // Create a plot window to show results
  "Results",                                     //
  results, 0, 3                                  // We want to plot column 3 against 0
);                                               //
                                                 //
plot.show();                                     // Show the plot window
                                                 //
for (double f = 0.1; f <= 10; f += 0.1) {        // Loop f from 0.1 to 10 in steps of 0.1
                                                 //
  lock.setTimeConstant(3.0/f)                    // Make sure TC is ~ 3x period
  lock.setOscFrequency(f);                       // Sets the frequency of the internal oscillator
                                                 //
  lock.waitForStableLock();                      // Makes program wait until the lock is stable
                                                 //
  double ref = lock.getRefAmplitude();           // Get the amplitude of the reference signal
  double mes = lock.getLockedAmplitude();        // Get the amplitude of the locked-on signal
                                                 //
  results.addData(                               // Add the data to the result list
    lock.getFrequency(),                         // 
    ref,                                         //
    mes,                                         //
    100*(Math.abs(ref - mes)/Math.max(ref,mes))  // Calculating percentage error
  );                                             //
                                                 //
}                                                //
                                                 //
results.output("SR830Errors.csv");               // Outputs the results as a CSV file
```