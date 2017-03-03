## JSON
    [
      {
        id : <collection id>,
        title : <collection title>,
        metadata : {
          <key> : <value>
        },
        properties: {
          <key> : <value>
        },
        representations : {
          download : {
            url : <url>,
            type : <type>,
            size : <size>
          },
          wms : {
           name : <name>,
           base_url : <wms url>
          }
        }
        products: [
          {
            id : <product id>,
            title : <product title>,
            metadata : {
              <key> : <value>
            },
            properties: {
              <key> : <value>
            },
            representations : {
              download : {
                url : <url>,
                type : <type>,
                size : <size>
              },
              wms : {
                name : <name>,
                base_url : <wms url>
             }
          }
       ]
    }
    ]

