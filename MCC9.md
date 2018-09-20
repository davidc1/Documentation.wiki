How to look at Pandora Consolidated Output [from Giuseppe]

```#include "larpandora/LArPandoraObjects/PFParticleMetadata.h"```

```...```

  ```art::InputTag PfInputTag("pandora");```

  ```art::ValidHandle<std::vector<recob::PFParticle> > inputPfParticle = e.getValidHandle<std::vector<recob::PFParticle> >(PfInputTag);```

  ```art::FindManyP< larpandoraobj::PFParticleMetadata > pfPartToMetadataAssoc(inputPfParticle, e, PfInputTag);```

    ```for (unsigned int inpf=0; inpf<inputPfParticle->size(); ++inpf) {```

    ```art::Ptr<recob::PFParticle> npfp(inputPfParticle,inpf);```

    ```std::cout << "inpf=" << inpf << " pdg=" << npfp->PdgCode() << " primary=" << npfp->IsPrimary() << " parent=" << npfp->Parent() << std::endl;```

      ```/*```

        ```Here's the structure of these Metadata```

        ```Primary PfParticles are either```

        ```1) IsClearCosmic = 1 (for unambiguous cosmics)```

        ```2) NuScore = 0.108586, SliceIndex = 1 (for cosmic slices)```

        ```3) IsNeutrino = 1, NuScore = 0.170914, SliceIndex = 2 (for the nu slice)```

        ```Then, for PfParticles that are daughter of the nu, the track score is saved, e.g.:```

        ```4) TrackScore = 0.671488```

        ```PfParticles that are not primary and that are not daugthers of the neutrino have empty Metadata```

       ```*/```

      ```const std::vector< art::Ptr<larpandoraobj::PFParticleMetadata> > &pfParticleMetadataList(pfPartToMetadataAssoc.at(inpf));```

      ```if (!pfParticleMetadataList.empty())```

        ```{```

               ```const art::Ptr<recob::PFParticle> pParticle(inputPfParticle, inpf);```

               ```for (unsigned int j=0; j<pfParticleMetadataList.size(); ++j)```

            ```{```

                   ```const art::Ptr<larpandoraobj::PFParticleMetadata> &pfParticleMetadata(pfParticleMetadataList.at(j));```

                   ```const pandora::PropertiesMap &pfParticlePropertiesMap(pfParticleMetadata->GetPropertiesMap());```

                   ```if (!pfParticlePropertiesMap.empty())```

                     ```std::cout << " Found PFParticle " << pParticle->Self() << " with: " << std::endl;```

                   ```for (pandora::PropertiesMap::const_iterator it = pfParticlePropertiesMap.begin(); it != pfParticlePropertiesMap.end(); ++it)```

                     ```std::cout << "  - " << it->first << " = " << it->second << std::endl;```

            ```}```

        ```}```

    ```}```

