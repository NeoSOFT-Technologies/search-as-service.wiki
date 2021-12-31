## Collections API

* The Collections API is used to create, remove, or reload collections.

 * Collection is a logical index spread across multiple servers. Core is that part of server which runs one collection. In non-distributed search, Single server running the Solr can have multiple collections and each of those collection is also a core. So collection and core are same if search is not distributed

* The response will include the status of the request and the new core names. If the status is anything other than "success", an error message will explain why the request failed.

## CREATE: Create a Collection
 For Example:
```

 public SolrResponseDTO create(String collectionName, String sku) {

        SolrResponseDTO solrResponseDTO=new SolrResponseDTO(collectionName);

        List<CapacityPlanProperties.Plan> capacityPlans = capacityPlanProperties.getPlans();
        CapacityPlanProperties.Plan selectedCapacityPlan=null;

        for (CapacityPlanProperties.Plan capacityPlan : capacityPlans) {
            if(capacityPlan.getSku().equals(sku)){
                selectedCapacityPlan=capacityPlan;
            }
        }

        if(selectedCapacityPlan==null){
            //INVALD SKU
            solrResponseDTO.setStatusCode(400);
            solrResponseDTO.setMessage("Invalid SKU: "+sku);
            return solrResponseDTO;
        }

        CollectionAdminRequest.Create request = CollectionAdminRequest.createCollection(collectionName, selectedCapacityPlan.getShards(), selectedCapacityPlan.getReplicas());

        HttpSolrClient solrClient = new HttpSolrClient.Builder(baseSolrUrl).build();


        request.setMaxShardsPerNode(selectedCapacityPlan.getShards()*selectedCapacityPlan.getReplicas());

        try {
            CollectionAdminResponse response = request.process(solrClient);
            solrResponseDTO.setStatusCode(200);
            solrResponseDTO.setMessage("Successfully created Solr Collection: "+collectionName);
        } catch (Exception e) {
            log.error(e.toString());
            solrResponseDTO.setStatusCode(400);
            solrResponseDTO.setMessage("Unable to create Solr Collection: "+collectionName+". Exception.");
        }

        return solrResponseDTO;
    }

```

## Rename: Rename a Collection
 For Example:

 In The below Example we are Rename a Collection by passing old collectionName and collectionNewName
```

 public SolrResponseDTO rename(String collectionName, String collectionNewName) {
        SolrResponseDTO solrResponseDTO=new SolrResponseDTO(collectionName);

        CollectionAdminRequest.Rename request = CollectionAdminRequest.renameCollection(collectionName,collectionNewName);

        HttpSolrClient solrClient = new HttpSolrClient.Builder(baseSolrUrl).build();

        try {
            CollectionAdminResponse response = request.process(solrClient);
            solrResponseDTO.setStatusCode(200);
            solrResponseDTO.setMessage("Successfully renamed Solr Collection: "+collectionName+" to "+collectionNewName);
        } catch (Exception e) {
            log.error(e.toString());
            solrResponseDTO.setStatusCode(400);
            solrResponseDTO.setMessage("Unable to rename Solr Collection: "+collectionName+". Exception.");
        }

        return solrResponseDTO;
    }

```