Welcome to the architectures wiki!
```
{
    "bundle": "Microsoft Azure",
    "providers" : {
        "azurerm" : {
            "version" : "3.10.0",
            "groups" : {
                "compute" : {
                    "resources" : {
                        "azurerm_virtual_machine" : {
                            "inputs" : {
                                "name" : {
                                    "required" : true,
                                    "type" : "string",
                                    "description" : "",
                                    "default" : "",
                                    "regex_validation" : ""
                                },
                                "storage_image_reference" : {
                                    "required" : false,
                                    "type" : "block",
                                    "allow_multiple" : false,
                                    "inputs" : {
                                        "publisher" : {
                                            "required" : true,
                                            "type" : "string",
                                            "description" : "",
                                            "default" : "",
                                            "regex_validation" : ""
                                        },
                                        "offer" : {
                                            "required" : true,
                                            "type" : "string",
                                            "description" : "",
                                            "default" : "",
                                            "regex_validation" : ""
                                        },
                                        "sku" : {
                                            "required" : true,
                                            "type" : "string",
                                            "description" : "",
                                            "default" : "",
                                            "regex_validation" : ""
                                        },
                                        "version" : {
                                            "required" : true,
                                            "type" : "string",
                                            "description" : "",
                                            "default" : "",
                                            "regex_validation" : ""
                                        }
                                    }
                                }
                            },
                            "outputs" : {

                            }
                        }
                    },
                    "data_sources" : {
                        "azurerm_virtual_machine" : {

                        }
                    }
                }
            }
        }
    }
}
```