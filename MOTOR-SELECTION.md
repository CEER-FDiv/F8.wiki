## 1. Mass of x-axis rod
        
             volume of x-axis supporter = length * breadth * height
                           =60.9 cm * 2 cm * 2 cm
             Actual volume of the x-axis = 243.6 cm^3
              Density of Aluminum = 2.7 g/cm^3

             Mass of x-axis supporter=volume of x-axis supporter * density
                        =243.6 * 2.7
                        =657.72 g

## 2.Mass of Y-axis rod
####
                 volume of y-axis supporter = length * breadth * height
                           =60.9 cm * 2 cm * 2 cm
                Actual volume of the y-axis = 243.6 cm^3
                Density of Aluminum = 2.7 g/cm^3

## ADAPTER CALCULATION


<!--StartFragment-->

Sl.No. | Component | Quantity | Voltage (V) | Current (mA) | Current Calculation
|-- | -- | -- | -- | -- | --|
|1 | Arduino | 1 | 5 | 250 | (1x250x1.5)= 375 mA|
|2 | Stepper Motor | 2 | 12 | 240x2=480 | (480x1x1.5) = 720 mA|
||| || Total Current | 2070 mA|


<!--EndFragment-->
</body>
</html>

               Mass of y-axis supporter=volume of y-axis supporter * density
                        =243.6 * 2.7
                        =657.72 g

## 3. Mass of linear bearings
      
          Mass of linear 2 bearings = 2 * 50
                                    = 100 g

## 4. Mass of Belt = 10 g

## 5. Mass of Extra materials (nuts, bolts, wires, roller) = 200 g

## 6. Mass of Gantry plate = 15.8 g
####
        Mass of two gantry plate = 15.8 * 2
                                  = 31.68 g
####
       Total load = Mass of x - axis supporter + Mass of  y-axis supporter + Mass of linear 
           bearings + Mass of roller + Mass of Belt + Mass of extra materials
          =657.72 + 657.72 + 100 + 10 + 200 +  31.6
          =1657.04 g
         Total load on two Motors = 1.67 kg
         Total load on one Motor =0.835 kg

## 7.Force calculation:
####   Coefficient of friction between Aluminum and Rubber = 0.6
  FORCE =  u * Total load on one motor
      F =  0.6 * 0.835
        = 0.501 kg

####
      Torque = Force * perpendicular distance * Factor of safety
         = 0.501 * 0.75 * 2
         = 0.7515 kg-cm
   Therefore we decided to choose 1.6 kg-cm torque stepper motor.