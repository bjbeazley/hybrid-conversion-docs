# Powertrain Architecture

This document is a high level design document for the powertrain.
It documents the decisions made regarding major components like the engine, transmission, and electric motor, as well as the reasoning behind those decisions.
High voltage battery placement is partially in scope of this module but exact placement and detailed design are covered by [High Voltage Architecture](system_design/high_voltage_architecture.md).


Detailed design documents will elaborate on implementation specifics at a later date.

## Drivetrain Layout

The IH Travelall/Travelette was available in rear wheel drive and all wheel drive models.
The all wheel drive model is shown below.

<figure markdown="span">
  ![Stock 4WD Travelall Drivetrain](images/travelall_awd_drivetrain.png)
  <figcaption>Stock 4WD Travelall Drivetrain</figcaption>
</figure>

The best place to put an electric motor is aft of the transfer case.
This allows the electric motor to power the rear wheels in EV mode, rear wheel drive (needs transfer case that is lubricated by rear output shaft spinning) or four wheel drive using hybrid electric and ICE power, and depending on how the electric motor is connected to the drivetrain may allow the ICE to power the front wheels in the event of an electric motor failure.

EV motors usually operate at much higher RPM than ICE engines.
Typically EV motors are integrated into a transaxle that includes a single speed reduction gearbox and differential to step down the low torque and high RPM of the motor to the high torque low RPM required at the wheels.
However, attaching an electric motor inline into a driveshaft requires the motor RPM to be stepped down to the driveshaft RPM (typically 3-4x the wheel RPM) and the differential must be removed or disabled.
There are two straightforward ways this can be done.

1. **Use a 4x4 transfer case and use what would normally be the front output as the electric motor input**

    This requires careful selection and potentially modification of the transfer case.
    Most transfer cases use helical gears which generate a thrust force when loaded. Changing the orientation of the transfer case and using what was intended to be an output as an input or vice versa can change the direction of thrust forces within the transfer case.
    Some transfer cases may have bearings which support thrust in either direction but many don't.
    Additionally, some chain driven or forced lubrication transfer cases may be sensitive to direction changes.

    Besides gear and bearing loading concerns, an additional gear reduction box is most likely required to step the motor RPM down before entering the transfer case.
    It may be possible to modify the transfer case to use the low range gears to step down the RPM from the motor, but that would require some analysis and / or testing to confirm transfer case reliability running continuously with an input at 6-10k RPM.
    Options for gear reduction boxes are small manual transmissions left in a fixed gear, or specialty EV reduction boxes aimed at EV conversions.

    Only EV motors which can be decoupled from their transaxle are well suited for this approach.
    Some EV motor cases are designed to be mated directly to their reduction gearbox and require custom fabrication of a cover to use separately.

2. **Modify an EV transaxle gear ratio and replace differential with spool**

    This involves replacing the gears inside an EV transaxle or fabricating an alternative output shaft from an intermediate gear reduction stage.
    Some EV motors like the Tesla LDU and Tesla model 3 have aftermarket gearing available specifically for EV conversions to change the reduction ratio from ~9:1 to ~3.55:1 so that it can be connected to a driveshaft instead of directly to the wheels.
    In order to use the drive unit inline in a driveshaft the differential must be removed or disabled.
    This can be done by machining a custom spool or by welding the spider gears.

Approach 2 is clearly simpler, takes less space, and may be cheaper if a custom EV specific reduction gearbox is required to make packaging work.

By combining information from various sources an approximate model of the Travelall frame and drivetrain was created for the purpose of determining motor placement.

<figure markdown="span">
  ![Travelall AWD drivetrain CAD](images/original_travelall_drivetrain_diagonal_view.png)
  <figcaption>Travelall AWD drivetrain CAD</figcaption>
</figure>

The following figure shows empty locations within the frame rails classified by feasibility for motor placement.
The green locations are ideal.
They allow placement of an electric motor connected to the transfer case by a short jackshaft with a nearly 0° u-joint angle and makes use of a space which cannot fit many battery modules.
The yellow locations are acceptable, if a motor cannot be made to fit in the green locations.
The yellow locations eat into prime real-estate for a large battery pack or fuel tank.
It may be required to modify crossmembers to make room for the jackshaft between the transfer case and motor.
The red locations near the transmission are not suitable because it is too small to fit an electric motor capable of propelling a Travelall/Travelette and a reduction gearbox.
It might be possible fit a motor if the transfer case is moved back, but this increases the angle of the rear driveshaft between the transfer case and rear axle, reducing u-joint life and makes it more difficult to add a front driveshaft in the future to convert four wheel drive.


<figure markdown="span">
  ![Possible Motor Locations](images/top_view_motor_location.png)
  <figcaption>Possible Motor Locations</figcaption>
</figure>


## Electric Motor Selection

There are many electric [motors](https://openinverter.org/wiki/Motors) which are suitable for electric vehicle conversion. 
Although any type of motor can work in theory, modern EVs use AC synchronous motors, generally permanent magnet synchronous motors (PMSMs) due to their high efficiency and power density. 
Used motors from commercial electric vehicles are much more cost effective than sourcing an industrial motor. Additionally, there are a limited number of EV conversion specific motors like the NetGain Hyper9 motor.

There are a small library of EV motors which the EV conversion community has figured out how to control.
Only motors which have been successfully used in EV conversions will be considered for this project.

### Tesla Model 3 Rear Drive Unit

The [Tesla Model 3 rear drive unit](https://openinverter.org/wiki/Tesla_Model_3_Rear_Drive_Unit) is an IPMSM motor used in 2017-present Model 3s.
It's common, and is still being made today.
It is capable of producing over 200 kW and available for as little as $500 from scrap yards.
The motor casting is integrated into the transaxle which includes a ~9:1 reduction ratio.
This motor is an attractive option because although it can't be easily separated from it's transaxle, there are aftermarket reduction gears available from (Fellten)[https://shop.fellten.com/shop/tm3rdu-gs3541-tesla-model-3-rear-drive-unit-reduction-gearset-3-54-1-13829] to reduce the ratio to 3.54:1.
If the differential is replaced by a spool or welded, the model 3 drive unit can be used inline with a driveshaft.

The estimated cost of reduction gears is $2000.
A spool would likely need to be custom machined which would likely run $1-2000.
Alternatively welding the spider gears of the differential would be essentially free.
If it's possible to weld the spider gears without preventing the drive unit from being disassembled later this is the preferred approach.

<figure markdown="span">
  ![Tesla Model 3 Rear Drive Unit](images/tesla_model_3_rear_drive_unit.jpg)
  <figcaption>Tesla Model 3 Rear Drive Unit</figcaption>
</figure>


The model 3 drive unit fits cleanly within the frame and does not interfere with the use of four wheel drive.
It may be possible to move the motor further towards the front of the vehicle to improve the rear driveshaft angle if a crossmember is modified.

<figure markdown="span">
  ![Drivetrain Model with Tesla Model 3 Motor](images/model3_drivetrain.png)
  <figcaption>Drivetrain Model with Tesla Model 3 Motor</figcaption>
</figure>

### Tesla Model S LDU and SDU

The Tesla Model S LDU (Large Drive Unit) and SDU (Small Drive Unit) fit within the frame.
Reduction gears are available for the LDU, however the LDU is much larger, heavier, produces significantly more power than necessary, and has reliability concerns with older units.
There are no reduction gear swaps available for the SDU.
Having custom gears machined would likely cost over $3000 with considerable design work.
The LDU and SDU are not going to be considered for these reasons.


### Nissan Leaf EM57 Motor

The [EM57](https://en.wikipedia.org/wiki/Nissan_EM_motor) is a PMSM motor used in the 2013-present nissan leaf is was capable of producing over 80 kW in all models (inverter limited).
It is extremely common, available for ~$300 USD or less used, with a large knowledge base on EV forums.
There are several companies which make brackets and adapter plates for EV conversion.
It is capable of spinning at over 10,000 rpm and operates most efficiently at full load around 6000 rpm necessitating an additional gearbox.
The EM57 is liquid cooled with the inverter directly mounted to the motor, although it is possible to relocate the inverter.

<figure markdown="span">
  ![EM57 Motor](images/em57.jpg)
  <figcaption>EM57 Motor</figcaption>
</figure>

Unfortunately, the EM57 motor is difficult to fit between the frame rails and the rear driveshaft due to the inverter mounts and other mounting points on the motor casting which extend furthest from the motor centerpoint.
It may be possible to trim / cut off parts of the motor but it is unknown how much trimming is possible before puncturing the cooling jacket.
The lowest-risk placement option is to plan on placing the motor behind the rear axle connected by a long jackshaft. This may require crossmember modification and sacrificing some battery capacity.
Another option would be fabricating a custom offset rear axle.

<figure markdown="span">
  ![Drivetrain Model with EM57](images/em57_drivetrain.png)
  <figcaption>Drivetrain Model with EM57</figcaption>
</figure>

<figure markdown="span">
  ![Drivetrain Model with EM57 Top View](images/em57_drivetrain_top_view.png)
  <figcaption>Drivetrain Model with EM57 Top View</figcaption>
</figure>


### Nissan Leaf EM61 Motor

The [EM61](https://en.wikipedia.org/wiki/Nissan_EM_motor) is a PMSM motor used in the first generation Nissan Leaf from 2010 to 2012 and was capable of producing 80 kW (inverter limited).
It is almost identical in specs to the EM57 motor, although slightly heavier, and also needs a reduction gearbox between the motor and the driveshaft.
The slimmer profile makes the EM61 easier in many cases to mount in EV conversion applications.
It is common, although less so than the EM57 and similarly available for around $300 USD used with a large community of knowledge and aftermarket support.

<figure markdown="span">
  ![EM61 Motor](images/em61.png)
  <figcaption>EM61 Motor with Adapter Plate</figcaption>
</figure>

The EM61 motor is slimmer than the EM57 motor due to the lack of integrated inverter.
It is possible to fit the EM61 between the frame rail and driveshaft.

<figure markdown="span">
  ![Drivetrain Model with EM61](images/em61_drivetrain.png)
  <figcaption>Drivetrain Model with EM61</figcaption>
</figure>

<figure markdown="span">
  ![Drivetrain Model with EM61 Top View](images/em61_drivetrain_top_view.png)
  <figcaption>Drivetrain Model with EM61 Top View</figcaption>
</figure>

### NetGain Hyper9 Motor

The [NetGain HyPer 9](https://www.go-ev.com/motors-hyper.html) is a Synchronous Reluctance Internal Permanent Magnet (SRIPM) motor often used in EV conversion. It is  capable of producing 95 kW peak, and [41.5](https://www.go-ev.com/PDFs/HyPer_9_108V_Continuous_Performance.pdf) kW continuously.
The HyPer 9 is capable of operating at up to 8000 rpm and reaches full power at 4000+ RPM so will need a reduction gearbox.
Is is very compact with high availability of parts support.
It is available new for ~\$3000 USD. Used, it is available for ~\$2-3k USD.

<figure markdown="span">
  ![HyPer9 Motor](images/hyper9.jpeg)
  <figcaption>HyPer9 Motor</figcaption>
</figure>

The HyPer 9 motor is even slimmer than the EM61 motor.
It is possible to fit the EM61 between the frame rail and driveshaft.

<figure markdown="span">
  ![Drivetrain Model with HyPer9](images/hyper9_drivetrain.png)
  <figcaption>Drivetrain Model with HyPer9</figcaption>
</figure>

<figure markdown="span">
  ![Drivetrain Model with HyPer9 Top View](images/hyper9_drivetrain_top_view.png)
  <figcaption>Drivetrain Model with HyPer9 Top View</figcaption>
</figure>2


### Summary

The Tesla Model 3 drive unit, EM61, and Hyper9 motors all fit within the frame.
The Model 3 motor does not require repurposing a transfer case to fit a motor inline or a separate gear reduction box and a jackshaft nor does it interfere with keeping four wheel drive.
It also uses the fewest number of drivetrain parts, universal joints etc. and has the fewest points of failure.
There are no single points of failures which can prevent power from reaching at least one axle.
Other options will require a second transfer case for four wheel drive which may be challenging to fit on the 119" wheelbase Travelall or a custom transfer case with two front and two rear outputs.
Four wheel drive is not a requirement for this project but it is desirable.

The Model 3 motor is the clear best choice.
If there are unforeseen issues integrating the motor that make it no longer feasible, the EM61 motor will be used instead.


## Engine Selection

The combustion engine is the largest part of the drivetrain which means it has the least flexibility on placement.
Realistically, it has to stay in the original location at the front of the vehicle.
Engine selection is also one of the most subjective aspects of this project which has implications on other aspects like the donor vehicle body.
There are many engines which are efficient, small, and light enough to work for this project.
The final selection may be determined by factors other than the project requirements like how cool I think they are or whether they are suitable for running on vegetable oil which I'm interested in doing in the future.

### Deutz 912

The [Deutz 912](https://www.deutzusa.com/fileadmin/contents/com/engines/datasheets/en/FL_912_Marine_EN.pdf) series are air cooled direct-injection diesel engines with individually replaceable cylinder liners or 'jugs'.
It is known for being extremely long lasting and fuel efficient.
It is available in 3-6 cylinder versions which share the same cylinder heads but different crankcases and crankshafts.
The 4 cylinder version (F4L912) produces 51 kW (68 hp) which is sufficient for this project.
It weighs 661 lbs dry. It does not need a radiator or coolant which gives this engine a weight and packaging advantage over similarly sized liquid cooled engines.
However, without a water cooling jacket dampening combustion vibration, it is commonly reported that Deutz 912 engines are noisy.
Additionally, when running vegetable oil as fuel, the engine coolant loop is often used to preheat the fuel to improve combustion, meaning a vegetable oil conversion on the Deutz 912 would require routing engine oil to a heat exchanger or using an external heater.

<figure markdown="span">
  ![Deutz F4L912](images/deutz_f4l912.jpg)
  <figcaption>Deutz F4L912</figcaption>
</figure>

<figure markdown="span">
  ![Deutz 912 Series HP and Torque Curve](images/deutz_912_hp_curve.png)
  <figcaption>Deutz 912 Series HP and Torque Curve</figcaption>
</figure>

### Cummins 4BT

The Cummins 4BT is a water cooled 4 cylinder, 3.9L directed-injection diesel engine.
It was produced from 1983-1997 in North America but production has continued in other parts of the world.
It produces up to 105 hp in stock form but is commonly modified to produce much more.
It does not have replaceable cylinder liners, although it is commonly bored and sleeved during rebuilds but it has to be mentioned regardless due to its popularity in engine swaps. 
The 4BT weighs approximately 750 lbs.
The 4BT is commonly reported to be noisy, but it is most likely quieter than the Deutz 912.

<figure markdown="span">
  ![Cummins 4BT](images/cummins_4bt.jpg)
  <figcaption>Cummins 4BT</figcaption>
</figure>

<figure markdown="span">
  ![Cummins 4BT HP and Torque Curve](images/cummins_4bt_torque_curve.png)
  <figcaption>Cummins 4BT HP and Torque Curve</figcaption>
</figure>

### Perkins 4.236

The Perkins 4.236 is a water cooled 4 cylinder, 236 cubic inch (3.9L) directed-injected diesel engine.
It was produced from 1964 and had a production run of over 30 years with over 2 million being made.
It has replaceable dry cylinder liners.
It can produce around 63 kW (86 hp).
It is surprisingly difficult to find information on the weight, with estimates ranging from 580 lbs to over 1200 lbs.
The figures on the upper end of that range are likely referring to entire gen-sets or auxiliary equipment.
The actual dry weight of the engine is likely on the lower end since it is generally accepted that the Perkins 4.236 is slightly lighter, and smaller than the Cummins 4BT.
The Perkins 4.236 is a noisier engine than most passenger car engines, but by many accounts it is quieter than the 4BT or Deutz 912.

<figure markdown="span">
  ![Perkins 4.236](images/perkins_4_236.jpeg)
  <figcaption>Perkins 4.236</figcaption>
</figure>

<figure markdown="span">
  ![Perkins 4.236 HP and Torque Curve](images/perkins_hp_curve.jpg)
  <figcaption>Perkins 4.236 HP and Torque Curve</figcaption>
</figure>

### Summary

Any of the engines mentioned above would make fine powerplants for a heavy-duty hybrid conversion.
They are all renowned for their efficiency and durability, and I think they are all cool in different ways.
I think the Deutz 912 series engines are extremely cool because of the replaceable cylinder jugs and being air cooled.
But it does make it more difficult to do a vegetable oil conversion in the future and I don't want to eliminate that possibility.
Ultimately, the Cummins 4BT is the best choice. It has the best aftermarket support and availability in North America.
Being liquid cooled it is the most straightforward to convert to run on vegetable oil eventually.

## Transmission Selection

As mentioned in the [Vehicle Control](vehicle_control_architecture.md#transmission) documentation it is not yet determined if a manual or automatic transmission will be used. The following sections cover transmission selection grouped by manual or automatic.

### Manual

#### New Venture Gear 4500 (NV4500)

The [NV4500](https://www.novak-adapt.com/knowledge/transmissions/manual/nv4500.html) is a 5 speed manual transmission used in GM and Dodge trucks in the 1990s and 2000s.
It is available with a wide or narrow gear ratio spread.
The narrow gear ratio spread will work better with the low RPM of the ICE so that each upshift doesn't require revving to redline only to lug it in the next gear.
The ratios for the narrow gears are as follows, along with the percent decrease in ratio from the previous gear.

| Gear | Ratio | Percent Decrease from Previous Gear
| --- | --- | --- |
| 1st | 5.61 | - |
| 2nd | 3.04 | 46% |
| 3rd | 1.67 | 45% |
| 4th | 1 | 40% |
| 5th | 0.74 | 26% |
| Reverse | 5.61 | - |

The NV4500 weighs around 195 lbs, and is 18.9" long.
The NV4500 has a separate bell housing which makes it easier to attach to different engines.
The NV4500 is rated for an input torque of [460 ft-lbs](https://4btengines.com/how-to-pick-the-right-transmission-for-your-4bt-cummins/?srsltid=AfmBOoopXrOEafVLXl0oa4Ln5MF7Tm1M9lwuARPaK-XaYYUYsaXTQq8p).

#### Ford ZF-5

The [ZF 5](https://www.dieselhub.com/transmission/zf-5-speed.html) is a 5 speed manual transmission used in Ford diesel trucks from 1987 to 1997.
The ZF 5 has a bellhousing integrated into the transmission casting making it challenging to use without a Ford engine and it will not be considered for this project.


#### Aisin AX-15

The Aisin [AX-15](https://4btengines.com/how-to-pick-the-right-transmission-for-your-4bt-cummins/?srsltid=AfmBOoopXrOEafVLXl0oa4Ln5MF7Tm1M9lwuARPaK-XaYYUYsaXTQq8p) transmission is a 5 speed manual transmission used in Jeeps and the Dodge Dakota from 1989 to 1999.
It has a separate bellhousing like the NV4500 making it easy to use with other engines with a custom bellhousing adapter.
The ratios for the gears are as follows, along with the percent decrease in ratio from the previous gear.

| Gear | Ratio | Percent Decrease from Previous Gear
| :-: | :-: | :-: |
| 1st | 3.83 | - |
| 2nd | 2.33 | 39% |
| 3rd | 1.44 | 38% |
| 4th | 1 | 31% |
| 5th | 0.79 | 21% |
| Reverse | 4.22 | - |

The AX-15 is light at only [88 lbs dry](https://www.jeepforum.com/threads/ax-15-weighs-how-much.632462/), without a bellhousing.
The AX-15 is rated for an input torque of 300 ft-lbs.

#### Decision Criteria

All of the transmissions are have overdrive top gears and are able to withstand the torque of a diesel engine.
This should result in excellent highway fuel economy since the engine RPMs can be kept below 2000 for fuel efficiency.

The AX-15 is a promising option due to the much lighter weight than the NV4500. The main concern is the taller first gear compared to the NV4500. The high weight of a Travelall/Travelette with the Cummins 4BT's 265 ft-lbs peak torque still makes it difficult to climb the steeper hills of San Francisco if the battery is dead without high differential gearing.

The steepest street in San Francisco is Bradford Street at at 41% grade ($\arctan(0.41) = 22.29 ^{\circ}$).
Assuming the Travelall/Travelette weighs 6000 lbs or 2700 kg (batteries will increase the weight beyond stock) it would take $2700 kg * 9.81m/s^2 \times \sin(22.29^{\circ}) = 10046 N$ of force to go up the hill.
Assuming 32" diameter tires the following table shows the maximum traction force at the road contact surface produced in first gear with several rear differential ratios assuming no drivetrain losses and using the peak torque of the Cummins 4BT of 265 ft-lbs.
With the increased torque of the 4BT, the AX-15 is still limited in its ability to climb steep grades without high differential gearing.

| Differential Ratio | Force (lbf) | Force (N) |
| :-: | :-: | :-: |
| 3.07 | 2,340.05 | 10,408.58 |
| 3.54 | 2,698.83 | 12,004.62 |
| 3.73 | 2,844.07 | 12,650.93 |
| 4.10 | 3,124.66 | 13,898.83 |

The following table shows the force produced by the NV4500 in first gear.

| Differential Ratio | Force (lbf) | Force (N) |
| :-: | :-: | :-: |
| 3.07 | 3,426.93 | 15,242.77 |
| 3.54 | 3,952.64 | 17,580.06 |
| 3.73 | 4,165.35 | 18,526.29 |
| 4.10 | 4,578.21 | 20,362.26 |

With the NV4500 it would be possible to make it up Bradford St. with all available differential ratios. For that reason, the NV4500 will be used for this project despite its weight.

### Automatic

All automatic transmissions would be equipped with a locking low stall torque converter aiming to put the stall speed around 1600 rpm which is near the peak torque of most diesel engines.
Torque converters allow slip between the transmission and engine which is especially useful when accelerating from a stop.
Torque converters can provide additional torque multiplication when the input and output speeds of the torque converter differ, increasing to a roughly 2x torque multiplication at the stall point.
This gives vehicles with automatic transmissions the ability to accelerate quickly from a stop or start move a heavy vehicle up a hill without an extremely low first gear ratio at the expense of efficiency since energy is wasted when the torque converter is slipping.
Locking torque converters can prevent the torque converter from slipping once the input and output speeds have equalized eliminating the inefficiency of slipping.

#### GM 4L60-E

The [4L60-E](https://www.novak-adapt.com/knowledge/transmissions/automatic/4l60e.html) transmission is a 4 speed automatic with a locking torque converter and a tall overdrive gear and was introduced in 1990.
It weighs roughly 146 lbs dry / 162 lbs wet and is 21.9" long including the bellhousing, which is removable.
It is electrically controlled allowing an external controller to perform gear shifts, control torque converter lockup, and adjust shift firmness.

| Gear | Ratio | Percent Decrease from Previous Gear
| :-: | :-: | :-: |
| 1st | 3.06 | - |
| 2nd | 1.63 | 46.7% |
| 3rd | 1 | 38.7% |
| 4th | 0.70 | 30% |
| Reverse | Not specified | - |

The 4L60 is light and the tall overdrive gear, locking torque converter, and electric control is attractive.
The primary downside is reports of poor reliability.
Common failures are the 3-4 clutch pack, sun gear, and shift solenoids.

#### GM 4L80-E

The [4L80-E](https://www.novak-adapt.com/knowledge/transmissions/automatic/4l80e.html) is a 4 speed automatic with a locking torque converter and a tall overdrive gear introduced in 1991 and a direct successor to the TH400 transmission used since 1964.
It is 26.25" long and weights 254 lbs dry with the torque converter and 262 lbs wet.
It is very similar to the 4L60 but intended for heavier duty applications and is less prone to failures.
It is also electronically controlled.
The 4L80 does not have a removable bellhousing although due to the transmission's popularity there are adapters to mate it to a variety of engines.

| Gear | Ratio | Percent Decrease from Previous Gear
| :-: | :-: | :-: |
| 1st | 2.48 | - |
| 2nd | 1.48 | 40.3% |
| 3rd | 1 | 32.4% |
| 4th | 0.70 | 30% |
| Reverse | 2.07 | - |

#### Ford E40D

The [E40D](https://www.dieselhub.com/transmission/e4od.html) is a 4 speed automatic with a locking torque converter and a tall overdrive gear.
It was in Ford trucks from 1989-1998.
It is around 31.5" long according to a user on the [Ranger Station](https://www.therangerstation.com/forums/threads/e4od-length.103934/) forum and weighs ~270 lbs.
It is unclear if this is wet or dry weight.
The E40D is electrically controlled and is considered to be very similar to the 4L80E.

| Gear | Ratio | Percent Decrease from Previous Gear
| :-: | :-: | :-: |
| 1st | 2.71 | - |
| 2nd | 1.538 | 43.2% |
| 3rd | 1 | 34.9% |
| 4th | 0.71 | 30% |
| Reverse | 2.07 | - |

#### Decision Criteria

All of these engines have tall overdrive gears which will keep the RPM low on the highway which improves fuel economy.
The following tables show the traction force produced at the tire contact surface with the road following the same assumptions as was outlined for the [manual transmissions](#decision-criteria). It is assumed that the 

**4L60**

| Differential Ratio | Force (lbf) | Force (N) |
| :----------------: | :---------: | :-------: |
|        3.07        |   3,738.8   |  16,629.7 |
|        3.54        |   4,312.2   |  19,180.6 |
|        3.73        |   4,543.6   |  20,210.2 |
|        4.10        |   4,993.6   |  22,212.8 |


**4L80**

| Differential Ratio | Force (lbf) | Force (N) |
| :----------------: | :---------: | :-------: |
|        3.07        |   3,029.5   |  13,475.4 |
|        3.54        |   3,494.2   |  15,541.5 |
|        3.73        |   3,682.8   |  16,380.4 |
|        4.10        |   4,047.5   |  18,002.7 |

**E40D**

| Differential Ratio | Force (lbf) | Force (N) |
| :----------------: | :---------: | :-------: |
|        3.07        |   3,310.6   |  14,725.6 |
|        3.54        |   3,818.4   |  16,984.8 |
|        3.73        |   4,024.0   |  17,898.9 |
|        4.10        |   4,422.8   |  19,672.5 |

All transmissions would be able to move the Travelall/Travelette up SF's Bradford St with all rear axle ratios, with the exception of the 4L80 with 3.07 gearing.
The E40D is the largest and heaviest, and being a Ford specific transmission doesn't have as much adapter support as the GM 4L60 and 4L80 so for that reason the E40D will not be used.
The 4L60 is the smallest and lightest and would be the clear choice if it weren't for concerns over reliability.
For that reason the 4L80 will be used, if this project uses an automatic transmission.

### Summary

#### Manual

If the project uses a manual transmission, the NV4500 transmission will be used behind the combustion engine because of the tall overdrive gear, and the low first gear that is able to get the Travelall/Travelette up steep San Francisco hills.

#### Automatic

If the project uses an automatic transmission, the 4L80 will be used because of the high overdrive gear, electronic shift control, and excellent reputation for reliability.

## Transfer Case Selection

Some sort of transfer case is needed to split power between the electric motor and combustion engine.
Normally part time 4x4 transfer cases are used to split torque from the engine to the front and rear axles.
They are built to handle extreme loads because the transfer case handles engine torque multiplied by the first gear ratio of the transmission.
In theory, it should be possible to connect one of the "outputs" on the transfer case to an electric motor allowing two inputs to power a single output shaft leading to the drive axle.

Because the electric motor is located to the rear of the transfer case the transfer case must have two input / outputs pointed to the rear of the vehicle.
Ordinarily in a 4x4 vehicle the side of the transfer case with two input / outputs points to the front of the vehicle, so the transfer case would need to be reversed to face the other direction.
Most transfer cases mount directly to the rear of a transmission via an adapter and are not possible to turn around without extensive work to fabricate an output housing on the usual input shaft.
The exception are divorced transfer cases.
A divorced transfer case means it was not mounted directly behind the transmission but instead connected via a short jackshaft and therefore has yokes or flanges on all input / output shafts.

4x4 International Travelalls/Travelettes came equipped with passenger drop transfer cases meaning the transfer case is offset to the passenger side when installed normally
Reversing the transfer case would mean the electric motor would have to be offset to the drivers side
This would work, but it prevents eventually converting the project to be four wheel drive (out of scope of this project but it would be nice to have the option).
Some transfer cases are possible to modify to have two front and two rear inputs / outputs vs the usual two front one rear.
There are also a couple aftermarket companies making transfer cases with two rear outputs for niche 6x6 vehicles.
By keeping the electric motor mounted on the passenger side it leaves the door open for installing a "6x6" transfer case in the future to drive a front axle.

To get an electric only drive mode with a reversed transfer case it must be possible to shift the transfer case into what would normally be a front wheel drive mode.
This is generally not an option with transfer cases without a "twin stick" modification, meaning that the two outputs can be engaged independently.
In general only gear driven transfer cases are possible to twin stick.
Gear driven cases are usually less efficient than their chain driven counterparts due to the increased rotating mass and gear oil lubrication vs the lighter rotating mass and ATF in chain driven cases.
Some OEMs spec ATF in their gear driven cases to improve efficiency.

Considering the need for a divorced, drivers drop, and twin stick modifiable transfer case there is one clear option: the NP205 used in 1970s Ford trucks.
It is a gear driven transfer case with manual shift and optional 4x4 sensor.
Aftermarket transfer cases would also work but are much more expensive than a used NP205.


## Fuel Tank

The IH Travelall/Travelette came from the factory with two fuel tank configurations. Some had a single large fuel tank between the frame rails behind the rear axle.
The other option was two smaller "saddle" fuel tanks mounted on the outside of the frame rail near the center of the vehicle.
The placement of the battery conflicts with the saddle tanks meaning that a rear gas tank is required.

<figure markdown="span">
  ![Rear Gas Tank](images/rear_gas_tank.png)
  <figcaption>Rear Gas Tank</figcaption>
</figure>

## Exhaust

The most convenient path to route the exhaust is along the inside of the driver's side frame rail.
To avoid letting exhaust fumes in to open windows the exhaust will be routed over the rear axle so that the tailpipe is behind all doors and retractable windows.
The exhaust pipe will be directed to the outside of the frame once it clears the rear axle to give as much clearance to the battery as possible. In addition, heat shielding will be installed between the exhaust and the battery.
The Cummins 4BT engine exhaust manifold is on the passenger side, so a crossover pipe will be required to direct the exhaust to the drivers side of the vehicle.
The crossover pipe will be located near the bellhousing between the engine and transmission.

<figure markdown="span">
  ![Exhaust Bottom View](images/exhaust_bottom_view.png)
  <figcaption>Exhaust Bottom View</figcaption>
</figure>

<figure markdown="span">
  ![Exhaust Ortho View](images/exhaust_ortho_view.png)
  <figcaption>Exhaust Ortho View</figcaption>
</figure>


## Steering

The 1960s IH Travelalls/Travelettes may or may not have power steering.
As mentioned in [Vehicle Control Architecture](vehicle_control_architecture.md#steering), non power steering is acceptable and assist will not be added, at least for now.
Travelalls/Travelettes may or may not have collapsible steering columns which is a safety concern so the steering column will be upgraded to use a collapsible column if not already equipped.

## Brakes

The 1960s Travelalls/Travelettes came with hydraulic drum brakes on all 4 wheels.
Depending on the year it may or may not have a dual circuit braking system which allows for partial brake function if either circuit fails compared to the old single circuit brakes which fail completely if any part of the system fails.
Drum brakes if correctly adjusted have excellent braking ability and will be kept.
If the donor vehicle has single circuit brakes they will be updated to dual circuit brakes.
If the donor vehicle has hydraulic power steering, hydroboost power steering may be added, otherwise brakes will be left with no power assist.

### Parking Brake

The Travelall/Travelette may have a parking brake on the driveshaft rather than on the rear drum brakes like most other models.
A driveshaft parking brake will likely have to be removed as part of the conversion.
If so, the rear drum brakes will be modified to include a parking brake cable.

## Controls

The following state diagram shows in more detail the implementation of the drive modes specified in the [Vehicle Control module](vehicle_control_architecture.md#drive-mode-selection).
In order to smoothly transition between drive modes, the transfer case must be shifted when the driveshafts are at approximately equal speeds.
For example, when switching between electric mode and hybrid mode first the engine must be on, then the engine must shift into an appropriate RPM for the desired power and road speed, then the engine RPMs are brought up to match the motor speed.
Once the motor and engine shafts are within ~50 rpm the transfer case can be shifted coupling the two shafts together.
Once the two motors are coupled, the gas motor can start to apply torque.
Not pictured in this diagram is error handling, transmission or throttle logic, or sensor reading.

```plantuml
@startuml sign_in_sequence  
  
title "Drive Mode State Diagram"  
  
[*] --> powered

state powered as "Powered" {

  powered --> hybrid_mode: Transfer case in Hybrid mode
  powered --> gas_mode: Transfer case in Gas mode
  powered --> electric_mode: Transfer case in Electric mode

  state hybrid_mode as "Hybrid Mode" {

    hybrid_mode --> coast_engine: Electric mode requested
    coast_engine --> shift_to_electric: Engine coasted and \nElectric speed requested

    hybrid_mode --> hybrid_mode: Hybrid mode requested

    state coast_engine as "Coast Engine"
    state shift_to_electric as "Shift To Electric"

  }

  state gas_mode as "Gas Mode" {

    gas_mode --> motor_speed_match: Hybrid or Electric mode requested
    motor_speed_match --> shifting_gas_to_hybrid: Motor speed matched and \nHybrid or Electric mode requested

    state motor_speed_match as "Motor Speed Matching"
    state shifting_gas_to_hybrid as "Shifting Gas to Hybrid"

    gas_mode --> gas_mode: Gas mode requested

  }

  state electric_mode as "Electric Mode" {

    electric_mode ----> engine_on: Engine started
    
    electric_mode --> starting_engine: Hybrid or Gas mode requested

    starting_engine -l-> electric_mode: Electric mode requested

    state starting_engine as "Starting Engine"

    state engine_on as "Engine On" {

      engine_on --> engine_on: Electric mode requested

      engine_on --> engine_rpm_matching: Hybrid or Gas mode requested
      engine_rpm_matching --> shifting_electric_to_hybrid: RPM matched and \nHybrid or Gas mode requested

      state engine_rpm_matching as "Engine RPM Matching"
      state shifting_electric_to_hybrid as "Shifting Electric To Hybrid"

    }

  }

}


```

### Sensors

The following sensors are required for the powertrain

- Engine Jackshaft speed
    - Can be done with a transfer case output shaft speed sensor.
    - Transfer case is switched backwards so the usual output shaft is connected to the transmission not the rear axle as originally intended.
- Motor Jackshaft speed
    - The EM61 motor already has a speed sensor built into the motor housing.
    - Using the fixed ratio of the reduction gearbox the jackshaft speed can be determined.
- Transfer case shift position sensor
    - Required to know what drive mode is active (gas, electric, hybrid, or neutral)
    - NP205 transfer case may have a 4x4 sensor which indicates whether the transfer case is in 4x4 mode or not. However, because a "twin stick" mod is required to get independ operation of each shaft of the transfer case this is not sufficient.
    - The best solution may be a sensor on the 4x4 actuator itself, or a custom sensor built into the transfer case.
- Engine RPM
    - The Perkins 4.236 sometimes came with a RPM sensor running off the flywheel depending on application. If the engine is not equipped with a RPM sensor one can be added.
- Transmission Neutral / Park sensors
    - To determine if the engine RPM is coupled to the jackshaft in order to perform engine RPM matching when coupling to the electric motor.
- Injection pump position sensor
    - Required to predict the torque produced by the engine at a given throttle position.
    - Dyno testing is required to create a map of engine RPM and injection pump position to torque.
- Pressure / Temperature Sensors (and boost sensor if engine has turbo)
    - Required to predict the power output of the engine at different ambient conditions than the conditions of the dyno test.


### Actuators

  The following actuators are required for the powertrain

- Transfer case shifter
    - The NP205 transfer case only came in manual shift, not electric shift.
    - Two linear actuators can be used to shift each shift rail.
    - Because of the possibility of transfer case binding lead screw actuators require additional care to prevent stalling and damaging the actuator
    - Pneumatic actuators are the best solution because they can shift quickly and hold pressure until a shift is complete if the gears are binding but requires an onboard air compressor.
- Injection pump actuator
    - An actuator is required to turn the throttle on the injection pump.
    - A servo motor would work well in this application although depending on the injection pump return spring strength a servo may be expensive.
    - Alternatives to a servo are a stepper motor or a DC motor with an encoder.

