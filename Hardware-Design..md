## Designing your flow bench

You may think that simply wiring up a MAF to an arduino and installing it in a length of pipe is all that you need to do, in a way it is, but there are some caveats to doing this. To get the best results, i.e. the most accurate and repeatable results, you need to consider how the air flows inside your flow bench and design your bench so that the MAF sensor is not influenced by disruptions to the airflow.

Here are some quick tips 

- Ensure you have a minimum of 400mm between MAF sensor and the test piece
- If you are using a reducer to change the size of your test port from 110mm to suit the size of your chosen MAF, ensure that there is 400mm between the reducer and both the test piece and MAF.
- Ensure you have a minimum of 400mm between the MAF piece and Vac source
- Adding a 90 degree fitting before the vac source will help remove turbulence

Typical setup:

From top to bottom

- 400mm long 100mm (4") section
- 100mm rubber connector
- LS2 MAF sensor
- 100mm rubber connector
- 400mm long 100mm (4") section
- 90 degree 
- 400mm long 100mm section into...
- Vac unit

Remember, the important aspect when designing your bench is to leave a minimum of 400mm after any change in direction or diameter to allow the flow to stabilise before it passes through the MAF. 

## Vac Source

In its simplest form you can use a regular shop vac as your vacuum source. This does have some limitations as it will only flow a finite amount of air. 

There is a warning function within the code that warns you if you are approaching the limits of your vacuum source. If your heads outflow your vac, then flow readings from higher valve lifts will all appear to the the same. This is because the flow reading will basically showing the maximum flow of the vac unit and not the flow of the head itself. Ideally your vac source needs to be able to provide a minimum of 120% of your expected flow.

You might also want to consider adding some form of vacuum bleed off so that you can bleed off excessive vacuum in the case of testing small or restrictive items.

If you want to flow higher numbers than a shop vac can produce, then you are probably looking at building your own vac source. This generally involves integrating multiple vacuum cleaner motors within a plenum box that can then be connected to the flow bench.

Consideration to how you can reverse the bench operation from vacuum to pressure for testing exhaust port flow is also a factor in your design. If you are just using a simple shop vac setup then you will need to make sure that it has both a 'Vac' and a 'Blow' port that can be connected to. If you a building a large separate vacuum source, it is worth considering making it with a pressure port on one end and a vacuum port on the other so that the bench can be easily and quickly swapped between operations. If you are building an all-in-one integrated plenum design bench you will need to use some form of flow management with flaps or sliding dividers inside to connect the test port to the blow or vac side of the motors as necessary. 

## Test surface

The business end of the bench is where you attach your test object to be measured. If you are testing a cylinder head, it is important that you mimic the cylinder beneath the head as it has a large influence on the flow characteristics. You also need to make sure that the bench inlet (the hole that you place your test object over) is of a suitable size to accommodate the typical range of heads and cylinder sizes that you may encounter.

110mm waste pipe is a perfect size that will accommodate most modern production vehicles. from go karts and motorcycles right up to small block chevy. This allows you make up interface plates that have a tube of the correct diameter to represent your cylinder. The tube will slide neatly inside the much larger 110mm pipe.

The test surface should also ideally be flat and large enough to safely support the weight of the cylinder head as well as be able to provide a seal between the bench surface and any adaptor used.

## Controls

You will need to mount the controls and displays somewhere. This is of course a very subjective thing and so there is no right or wrong way of doing this. However it is worth considering that you ideally need the controls and display to be easy accessible whilst using the bench. One easy to implement solution is to mount everything inside of a suitable enclosure and then mount this to the wall behind the bench or the rear of the bench itself.

Some consideration should be made to future modification of the bench should you want to integrate auto valve mapping at a later date (a future planned feature) as you will need to house stepper motor drivers and an additional PSU

Support for operation of the bench using a tablet is planned for the V2 release. 