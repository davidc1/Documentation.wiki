Output of [geometry test module](https://github.com/davidc1/GammaCatcher/blob/develop/TestGeometry_module.cc):

    wire2cm : 0.3
    time2cm : 0.0557179
    trigger offset [cm] : 44.5744
    Y,Z : [0, 500] cm ->  Y-plane wire 499.75
    [w,t] = [1000,1000] goes to cm : [300, 11.1436] 

* Going from 2D hits to cm coordinates:

For hits: 

    (hit->PeakTime() - detp->TriggerOffset()) * _time2cm,
    hit->WireID().Wire * _wire2cm,

For clusters:

    auto const& w = clus->EndWire()   * _wire2cm;
    auto const& t = (clus->EndTick()   - detp->TriggerOffset()) * _time2cm;


* Going from 3D points to 2D cm coordinates:

To go from 3D points from reconstructed tracks/vertices to 2D wire/time coordinates in cm units:

      auto wire = geom->WireCoordinate(vtx[1],vtx[2],geo::PlaneID(0,0,pl)) * _wire2cm;
      auto time = vtx[0];