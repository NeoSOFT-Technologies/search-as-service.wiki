## Collections API

* The Collections API is used to create, remove, or reload collections.

In the context of SolrCloud you can use it to create collections with a specific number of shards and replicas, move replicas or shards, and create or delete collection aliases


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