# Power calculations:
## 1. Volume of acrylic sheets

length* breadth* height

30 * 25 * 0.4

V=300cm^3

Rho=1.15

Mac=300*1.15=690g

Mac=0.690kg

## 2.Mass of motors:

300*5=1.5kg

## 3.Mass of dispensing wheel:

100g=0.1kg

## 4.Mass of soil separator:

250g=0.25kg

## Mass of soil leveler:

200g=0.2kg

## Total mass:
Mac + Mm + Mdw + Mss + Msl= 0.690+0.625+0.1

Total mass=1.415kg

LSM=1.415/4

LSM=0.353

## Force

Coefficient of friction=0.6

Friction = mass * u * FOS

         = 0.353 *  0.6 * 1.5

Friction = 0.3183N

Torque = friction * radius

       = 0.3183 * 5

Torque = 1.59

## Power calculation

| For 5V | For 12V |
|-----|------|
|Arduino mega=1|DC motor=4|
|200mA|60 rpm * 4|
|200mA+300mA=500mA|300mA * 4=1200mA|
|FOS=1.5|FOS=1.5|
|500mA * 1.5=750mA|1200mA * 1.5=1800mA|
|=0.75A @ 5V=1A|=1.8A @ 12V=2A2|

## Selection of adaptor 

After performing calculation we conclude that we require 4 dc motors of 60 rpm we need 1 adaptor of 2A @ 12V and 1A @ 5V.






 
