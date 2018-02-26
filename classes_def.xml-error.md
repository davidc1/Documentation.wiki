You need something like this in a classes_def.xml file to load the new data products:
                                                                                                                                 
    <lcgdict>
    <class name="art::Assns<anab::T0,simb::MCTruth,void>"/>
    <class name="art::Assns<simb::MCTruth,anab::T0,void>"/>
    <class name="art::Wrapper<art::Assns<simb::MCTruth,anab::T0,void> >"/>
    <class name="art::Wrapper<art::Assns<anab::T0,simb::MCTruth,void> >"/>
    </lcgdict>
