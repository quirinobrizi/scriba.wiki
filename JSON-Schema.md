```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "id": "http://jsonschema.net",
  "type": "object",
  "properties": {
    "version": {
      "id": "http://jsonschema.net/version",
      "type": "string"
    },
    "environments": {
      "id": "http://jsonschema.net/environments",
      "type": "array",
      "items": {
        "id": "http://jsonschema.net/environments/0",
        "type": "object",
        "properties": {
          "name": {
            "id": "http://jsonschema.net/environments/0/name",
            "type": "string"
          },
          "endpoint": {
            "id": "http://jsonschema.net/environments/0/endpoint",
            "type": "string"
          }
        }
      }
    },
    "documents": {
      "id": "http://jsonschema.net/documents",
      "type": "array",
      "items": [
        {
          "id": "http://jsonschema.net/documents/0",
          "type": "object",
          "properties": {
            "httpMethod": {
              "id": "http://jsonschema.net/documents/0/httpMethod",
              "type": "string"
            },
            "name": {
              "id": "http://jsonschema.net/documents/0/name",
              "type": "string"
            },
            "path": {
              "id": "http://jsonschema.net/documents/0/path",
              "type": "string"
            },
            "description": {
              "id": "http://jsonschema.net/documents/0/description",
              "type": "string"
            },
            "consumes": {
              "id": "http://jsonschema.net/documents/0/consumes",
              "type": "array",
              "items": {
                "id": "http://jsonschema.net/documents/0/consumes/0",
                "type": "string"
              }
            },
            "produces": {
              "id": "http://jsonschema.net/documents/0/produces",
              "type": "array",
              "items": {
                "id": "http://jsonschema.net/documents/0/produces/0",
                "type": "string"
              }
            },
            "parameters": {
              "id": "http://jsonschema.net/documents/0/parameters",
              "type": "object",
              "properties": {
                "path": {
                  "id": "http://jsonschema.net/documents/0/parameters/path",
                  "type": "array",
                  "items": []
                },
                "form": {
                  "id": "http://jsonschema.net/documents/0/parameters/form",
                  "type": "array",
                  "items": []
                },
                "query": {
                  "id": "http://jsonschema.net/documents/0/parameters/query",
                  "type": "array",
                  "items": []
                },
                "header": {
                  "id": "http://jsonschema.net/documents/0/parameters/header",
                  "type": "array",
                  "items": []
                }
              }
            },
            "payloads": {
              "id": "http://jsonschema.net/documents/0/payloads",
              "type": "object",
              "properties": {
                "request": {
                  "id": "http://jsonschema.net/documents/0/payloads/request",
                  "type": "array",
                  "items": {
                    "id": "http://jsonschema.net/documents/0/payloads/request/0",
                    "type": "object",
                    "properties": {
                      "nullable": {
                        "id": "http://jsonschema.net/documents/0/payloads/request/0/nullable",
                        "type": "boolean"
                      },
                      "constraints": {
                        "id": "http://jsonschema.net/documents/0/payloads/request/0/constraints",
                        "type": "array",
                        "items": {
                          "id": "http://jsonschema.net/documents/0/payloads/request/0/constraints/0",
                          "type": "object",
                          "properties": {
                            "constraint": {
                              "id": "http://jsonschema.net/documents/0/payloads/request/0/constraints/0/constraint",
                              "type": "string"
                            },
                            "type": {
                              "id": "http://jsonschema.net/documents/0/payloads/request/0/constraints/0/type",
                              "type": "string"
                            }
                          }
                        }
                      },
                      "type": {
                        "id": "http://jsonschema.net/documents/0/payloads/request/0/type",
                        "type": "string"
                      },
                      "collection": {
                        "id": "http://jsonschema.net/documents/0/payloads/request/0/collection",
                        "type": "boolean"
                      },
                      "properties": {
                        "id": "http://jsonschema.net/documents/0/payloads/request/0/properties",
                        "type": "array",
                        "items": [
                          {
                            "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/0",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/0/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/0/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/0/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/1",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/1/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/1/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/1/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/2",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/2/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/2/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/2/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/3",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/3/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/3/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/3/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/4",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/4/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/4/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/4/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/5",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/5/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/5/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/0/payloads/request/0/properties/5/type",
                                "type": "string"
                              }
                            }
                          }
                        ]
                      }
                    }
                  }
                },
                "response": {
                  "id": "http://jsonschema.net/documents/0/payloads/response",
                  "type": "array",
                  "items": {
                    "id": "http://jsonschema.net/documents/0/payloads/response/0",
                    "type": "object",
                    "properties": {
                      "nullable": {
                        "id": "http://jsonschema.net/documents/0/payloads/response/0/nullable",
                        "type": "boolean"
                      },
                      "type": {
                        "id": "http://jsonschema.net/documents/0/payloads/response/0/type",
                        "type": "string"
                      },
                      "collection": {
                        "id": "http://jsonschema.net/documents/0/payloads/response/0/collection",
                        "type": "boolean"
                      },
                      "properties": {
                        "id": "http://jsonschema.net/documents/0/payloads/response/0/properties",
                        "type": "array",
                        "items": [
                          {
                            "id": "http://jsonschema.net/documents/0/payloads/response/0/properties/0",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/0/payloads/response/0/properties/0/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/0/payloads/response/0/properties/0/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/0/payloads/response/0/properties/0/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/0/payloads/response/0/properties/1",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/0/payloads/response/0/properties/1/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/0/payloads/response/0/properties/1/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/0/payloads/response/0/properties/1/type",
                                "type": "string"
                              }
                            }
                          }
                        ]
                      }
                    }
                  }
                }
              }
            },
            "messages": {
              "id": "http://jsonschema.net/documents/0/messages",
              "type": "array",
              "items": [
                {
                  "id": "http://jsonschema.net/documents/0/messages/0",
                  "type": "object",
                  "properties": {
                    "status": {
                      "id": "http://jsonschema.net/documents/0/messages/0/status",
                      "type": "integer"
                    },
                    "message": {
                      "id": "http://jsonschema.net/documents/0/messages/0/message",
                      "type": "string"
                    },
                    "success": {
                      "id": "http://jsonschema.net/documents/0/messages/0/success",
                      "type": "boolean"
                    }
                  }
                },
                {
                  "id": "http://jsonschema.net/documents/0/messages/1",
                  "type": "object",
                  "properties": {
                    "status": {
                      "id": "http://jsonschema.net/documents/0/messages/1/status",
                      "type": "integer"
                    },
                    "message": {
                      "id": "http://jsonschema.net/documents/0/messages/1/message",
                      "type": "string"
                    },
                    "success": {
                      "id": "http://jsonschema.net/documents/0/messages/1/success",
                      "type": "boolean"
                    }
                  }
                }
              ]
            }
          }
        },
        {
          "id": "http://jsonschema.net/documents/1",
          "type": "object",
          "properties": {
            "httpMethod": {
              "id": "http://jsonschema.net/documents/1/httpMethod",
              "type": "string"
            },
            "name": {
              "id": "http://jsonschema.net/documents/1/name",
              "type": "string"
            },
            "path": {
              "id": "http://jsonschema.net/documents/1/path",
              "type": "string"
            },
            "description": {
              "id": "http://jsonschema.net/documents/1/description",
              "type": "string"
            },
            "produces": {
              "id": "http://jsonschema.net/documents/1/produces",
              "type": "array",
              "items": {
                "id": "http://jsonschema.net/documents/1/produces/0",
                "type": "string"
              }
            },
            "parameters": {
              "id": "http://jsonschema.net/documents/1/parameters",
              "type": "object",
              "properties": {
                "path": {
                  "id": "http://jsonschema.net/documents/1/parameters/path",
                  "type": "array",
                  "items": [
                    {
                      "id": "http://jsonschema.net/documents/1/parameters/path/0",
                      "type": "object",
                      "properties": {
                        "name": {
                          "id": "http://jsonschema.net/documents/1/parameters/path/0/name",
                          "type": "string"
                        },
                        "nullable": {
                          "id": "http://jsonschema.net/documents/1/parameters/path/0/nullable",
                          "type": "boolean"
                        },
                        "constraints": {
                          "id": "http://jsonschema.net/documents/1/parameters/path/0/constraints",
                          "type": "array",
                          "items": {
                            "id": "http://jsonschema.net/documents/1/parameters/path/0/constraints/0",
                            "type": "object",
                            "properties": {
                              "constraint": {
                                "id": "http://jsonschema.net/documents/1/parameters/path/0/constraints/0/constraint",
                                "type": "string"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/1/parameters/path/0/constraints/0/type",
                                "type": "string"
                              }
                            }
                          }
                        },
                        "type": {
                          "id": "http://jsonschema.net/documents/1/parameters/path/0/type",
                          "type": "string"
                        }
                      }
                    },
                    {
                      "id": "http://jsonschema.net/documents/1/parameters/path/1",
                      "type": "object",
                      "properties": {
                        "name": {
                          "id": "http://jsonschema.net/documents/1/parameters/path/1/name",
                          "type": "string"
                        },
                        "nullable": {
                          "id": "http://jsonschema.net/documents/1/parameters/path/1/nullable",
                          "type": "boolean"
                        },
                        "constraints": {
                          "id": "http://jsonschema.net/documents/1/parameters/path/1/constraints",
                          "type": "array",
                          "items": {
                            "id": "http://jsonschema.net/documents/1/parameters/path/1/constraints/0",
                            "type": "object",
                            "properties": {
                              "constraint": {
                                "id": "http://jsonschema.net/documents/1/parameters/path/1/constraints/0/constraint",
                                "type": "string"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/1/parameters/path/1/constraints/0/type",
                                "type": "string"
                              }
                            }
                          }
                        },
                        "type": {
                          "id": "http://jsonschema.net/documents/1/parameters/path/1/type",
                          "type": "string"
                        }
                      }
                    }
                  ]
                },
                "form": {
                  "id": "http://jsonschema.net/documents/1/parameters/form",
                  "type": "array",
                  "items": []
                },
                "query": {
                  "id": "http://jsonschema.net/documents/1/parameters/query",
                  "type": "array",
                  "items": []
                },
                "header": {
                  "id": "http://jsonschema.net/documents/1/parameters/header",
                  "type": "array",
                  "items": []
                }
              }
            },
            "payloads": {
              "id": "http://jsonschema.net/documents/1/payloads",
              "type": "object",
              "properties": {
                "request": {
                  "id": "http://jsonschema.net/documents/1/payloads/request",
                  "type": "array",
                  "items": []
                },
                "response": {
                  "id": "http://jsonschema.net/documents/1/payloads/response",
                  "type": "array",
                  "items": {
                    "id": "http://jsonschema.net/documents/1/payloads/response/0",
                    "type": "object",
                    "properties": {
                      "nullable": {
                        "id": "http://jsonschema.net/documents/1/payloads/response/0/nullable",
                        "type": "boolean"
                      },
                      "type": {
                        "id": "http://jsonschema.net/documents/1/payloads/response/0/type",
                        "type": "string"
                      },
                      "collection": {
                        "id": "http://jsonschema.net/documents/1/payloads/response/0/collection",
                        "type": "boolean"
                      },
                      "properties": {
                        "id": "http://jsonschema.net/documents/1/payloads/response/0/properties",
                        "type": "array",
                        "items": [
                          {
                            "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/0",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/0/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/0/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/0/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/1",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/1/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/1/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/1/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/2",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/2/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/2/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/2/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/3",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/3/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/3/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/3/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/4",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/4/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/4/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/4/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/5",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/5/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/5/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/1/payloads/response/0/properties/5/type",
                                "type": "string"
                              }
                            }
                          }
                        ]
                      }
                    }
                  }
                }
              }
            },
            "messages": {
              "id": "http://jsonschema.net/documents/1/messages",
              "type": "array",
              "items": [
                {
                  "id": "http://jsonschema.net/documents/1/messages/0",
                  "type": "object",
                  "properties": {
                    "status": {
                      "id": "http://jsonschema.net/documents/1/messages/0/status",
                      "type": "integer"
                    },
                    "message": {
                      "id": "http://jsonschema.net/documents/1/messages/0/message",
                      "type": "string"
                    },
                    "success": {
                      "id": "http://jsonschema.net/documents/1/messages/0/success",
                      "type": "boolean"
                    }
                  }
                },
                {
                  "id": "http://jsonschema.net/documents/1/messages/1",
                  "type": "object",
                  "properties": {
                    "status": {
                      "id": "http://jsonschema.net/documents/1/messages/1/status",
                      "type": "integer"
                    },
                    "message": {
                      "id": "http://jsonschema.net/documents/1/messages/1/message",
                      "type": "string"
                    },
                    "success": {
                      "id": "http://jsonschema.net/documents/1/messages/1/success",
                      "type": "boolean"
                    }
                  }
                },
                {
                  "id": "http://jsonschema.net/documents/1/messages/2",
                  "type": "object",
                  "properties": {
                    "status": {
                      "id": "http://jsonschema.net/documents/1/messages/2/status",
                      "type": "integer"
                    },
                    "message": {
                      "id": "http://jsonschema.net/documents/1/messages/2/message",
                      "type": "string"
                    },
                    "success": {
                      "id": "http://jsonschema.net/documents/1/messages/2/success",
                      "type": "boolean"
                    }
                  }
                }
              ]
            }
          }
        },
        {
          "id": "http://jsonschema.net/documents/2",
          "type": "object",
          "properties": {
            "httpMethod": {
              "id": "http://jsonschema.net/documents/2/httpMethod",
              "type": "string"
            },
            "name": {
              "id": "http://jsonschema.net/documents/2/name",
              "type": "string"
            },
            "path": {
              "id": "http://jsonschema.net/documents/2/path",
              "type": "string"
            },
            "description": {
              "id": "http://jsonschema.net/documents/2/description",
              "type": "string"
            },
            "produces": {
              "id": "http://jsonschema.net/documents/2/produces",
              "type": "array",
              "items": {
                "id": "http://jsonschema.net/documents/2/produces/0",
                "type": "string"
              }
            },
            "parameters": {
              "id": "http://jsonschema.net/documents/2/parameters",
              "type": "object",
              "properties": {
                "path": {
                  "id": "http://jsonschema.net/documents/2/parameters/path",
                  "type": "array",
                  "items": {
                    "id": "http://jsonschema.net/documents/2/parameters/path/0",
                    "type": "object",
                    "properties": {
                      "name": {
                        "id": "http://jsonschema.net/documents/2/parameters/path/0/name",
                        "type": "string"
                      },
                      "nullable": {
                        "id": "http://jsonschema.net/documents/2/parameters/path/0/nullable",
                        "type": "boolean"
                      },
                      "constraints": {
                        "id": "http://jsonschema.net/documents/2/parameters/path/0/constraints",
                        "type": "array",
                        "items": {
                          "id": "http://jsonschema.net/documents/2/parameters/path/0/constraints/0",
                          "type": "object",
                          "properties": {
                            "constraint": {
                              "id": "http://jsonschema.net/documents/2/parameters/path/0/constraints/0/constraint",
                              "type": "string"
                            },
                            "type": {
                              "id": "http://jsonschema.net/documents/2/parameters/path/0/constraints/0/type",
                              "type": "string"
                            }
                          }
                        }
                      },
                      "type": {
                        "id": "http://jsonschema.net/documents/2/parameters/path/0/type",
                        "type": "string"
                      }
                    }
                  }
                },
                "form": {
                  "id": "http://jsonschema.net/documents/2/parameters/form",
                  "type": "array",
                  "items": []
                },
                "query": {
                  "id": "http://jsonschema.net/documents/2/parameters/query",
                  "type": "array",
                  "items": []
                },
                "header": {
                  "id": "http://jsonschema.net/documents/2/parameters/header",
                  "type": "array",
                  "items": []
                }
              }
            },
            "payloads": {
              "id": "http://jsonschema.net/documents/2/payloads",
              "type": "object",
              "properties": {
                "request": {
                  "id": "http://jsonschema.net/documents/2/payloads/request",
                  "type": "array",
                  "items": []
                },
                "response": {
                  "id": "http://jsonschema.net/documents/2/payloads/response",
                  "type": "array",
                  "items": {
                    "id": "http://jsonschema.net/documents/2/payloads/response/0",
                    "type": "object",
                    "properties": {
                      "nullable": {
                        "id": "http://jsonschema.net/documents/2/payloads/response/0/nullable",
                        "type": "boolean"
                      },
                      "type": {
                        "id": "http://jsonschema.net/documents/2/payloads/response/0/type",
                        "type": "string"
                      },
                      "collection": {
                        "id": "http://jsonschema.net/documents/2/payloads/response/0/collection",
                        "type": "boolean"
                      },
                      "properties": {
                        "id": "http://jsonschema.net/documents/2/payloads/response/0/properties",
                        "type": "array",
                        "items": [
                          {
                            "id": "http://jsonschema.net/documents/2/payloads/response/0/properties/0",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/2/payloads/response/0/properties/0/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/2/payloads/response/0/properties/0/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/2/payloads/response/0/properties/0/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/2/payloads/response/0/properties/1",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/2/payloads/response/0/properties/1/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/2/payloads/response/0/properties/1/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/2/payloads/response/0/properties/1/type",
                                "type": "string"
                              }
                            }
                          }
                        ]
                      }
                    }
                  }
                }
              }
            },
            "messages": {
              "id": "http://jsonschema.net/documents/2/messages",
              "type": "array",
              "items": [
                {
                  "id": "http://jsonschema.net/documents/2/messages/0",
                  "type": "object",
                  "properties": {
                    "status": {
                      "id": "http://jsonschema.net/documents/2/messages/0/status",
                      "type": "integer"
                    },
                    "message": {
                      "id": "http://jsonschema.net/documents/2/messages/0/message",
                      "type": "string"
                    },
                    "success": {
                      "id": "http://jsonschema.net/documents/2/messages/0/success",
                      "type": "boolean"
                    }
                  }
                },
                {
                  "id": "http://jsonschema.net/documents/2/messages/1",
                  "type": "object",
                  "properties": {
                    "status": {
                      "id": "http://jsonschema.net/documents/2/messages/1/status",
                      "type": "integer"
                    },
                    "message": {
                      "id": "http://jsonschema.net/documents/2/messages/1/message",
                      "type": "string"
                    },
                    "success": {
                      "id": "http://jsonschema.net/documents/2/messages/1/success",
                      "type": "boolean"
                    }
                  }
                }
              ]
            }
          }
        },
        {
          "id": "http://jsonschema.net/documents/3",
          "type": "object",
          "properties": {
            "httpMethod": {
              "id": "http://jsonschema.net/documents/3/httpMethod",
              "type": "string"
            },
            "name": {
              "id": "http://jsonschema.net/documents/3/name",
              "type": "string"
            },
            "path": {
              "id": "http://jsonschema.net/documents/3/path",
              "type": "string"
            },
            "description": {
              "id": "http://jsonschema.net/documents/3/description",
              "type": "string"
            },
            "produces": {
              "id": "http://jsonschema.net/documents/3/produces",
              "type": "array",
              "items": {
                "id": "http://jsonschema.net/documents/3/produces/0",
                "type": "string"
              }
            },
            "parameters": {
              "id": "http://jsonschema.net/documents/3/parameters",
              "type": "object",
              "properties": {
                "path": {
                  "id": "http://jsonschema.net/documents/3/parameters/path",
                  "type": "array",
                  "items": [
                    {
                      "id": "http://jsonschema.net/documents/3/parameters/path/0",
                      "type": "object",
                      "properties": {
                        "name": {
                          "id": "http://jsonschema.net/documents/3/parameters/path/0/name",
                          "type": "string"
                        },
                        "nullable": {
                          "id": "http://jsonschema.net/documents/3/parameters/path/0/nullable",
                          "type": "boolean"
                        },
                        "constraints": {
                          "id": "http://jsonschema.net/documents/3/parameters/path/0/constraints",
                          "type": "array",
                          "items": {
                            "id": "http://jsonschema.net/documents/3/parameters/path/0/constraints/0",
                            "type": "object",
                            "properties": {
                              "constraint": {
                                "id": "http://jsonschema.net/documents/3/parameters/path/0/constraints/0/constraint",
                                "type": "string"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/3/parameters/path/0/constraints/0/type",
                                "type": "string"
                              }
                            }
                          }
                        },
                        "type": {
                          "id": "http://jsonschema.net/documents/3/parameters/path/0/type",
                          "type": "string"
                        }
                      }
                    },
                    {
                      "id": "http://jsonschema.net/documents/3/parameters/path/1",
                      "type": "object",
                      "properties": {
                        "name": {
                          "id": "http://jsonschema.net/documents/3/parameters/path/1/name",
                          "type": "string"
                        },
                        "nullable": {
                          "id": "http://jsonschema.net/documents/3/parameters/path/1/nullable",
                          "type": "boolean"
                        },
                        "constraints": {
                          "id": "http://jsonschema.net/documents/3/parameters/path/1/constraints",
                          "type": "array",
                          "items": {
                            "id": "http://jsonschema.net/documents/3/parameters/path/1/constraints/0",
                            "type": "object",
                            "properties": {
                              "constraint": {
                                "id": "http://jsonschema.net/documents/3/parameters/path/1/constraints/0/constraint",
                                "type": "string"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/3/parameters/path/1/constraints/0/type",
                                "type": "string"
                              }
                            }
                          }
                        },
                        "type": {
                          "id": "http://jsonschema.net/documents/3/parameters/path/1/type",
                          "type": "string"
                        }
                      }
                    },
                    {
                      "id": "http://jsonschema.net/documents/3/parameters/path/2",
                      "type": "object",
                      "properties": {
                        "name": {
                          "id": "http://jsonschema.net/documents/3/parameters/path/2/name",
                          "type": "string"
                        },
                        "nullable": {
                          "id": "http://jsonschema.net/documents/3/parameters/path/2/nullable",
                          "type": "boolean"
                        },
                        "constraints": {
                          "id": "http://jsonschema.net/documents/3/parameters/path/2/constraints",
                          "type": "array",
                          "items": {
                            "id": "http://jsonschema.net/documents/3/parameters/path/2/constraints/0",
                            "type": "object",
                            "properties": {
                              "constraint": {
                                "id": "http://jsonschema.net/documents/3/parameters/path/2/constraints/0/constraint",
                                "type": "string"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/3/parameters/path/2/constraints/0/type",
                                "type": "string"
                              }
                            }
                          }
                        },
                        "type": {
                          "id": "http://jsonschema.net/documents/3/parameters/path/2/type",
                          "type": "string"
                        }
                      }
                    }
                  ]
                },
                "form": {
                  "id": "http://jsonschema.net/documents/3/parameters/form",
                  "type": "array",
                  "items": []
                },
                "query": {
                  "id": "http://jsonschema.net/documents/3/parameters/query",
                  "type": "array",
                  "items": []
                },
                "header": {
                  "id": "http://jsonschema.net/documents/3/parameters/header",
                  "type": "array",
                  "items": []
                }
              }
            },
            "payloads": {
              "id": "http://jsonschema.net/documents/3/payloads",
              "type": "object",
              "properties": {
                "request": {
                  "id": "http://jsonschema.net/documents/3/payloads/request",
                  "type": "array",
                  "items": []
                },
                "response": {
                  "id": "http://jsonschema.net/documents/3/payloads/response",
                  "type": "array",
                  "items": {
                    "id": "http://jsonschema.net/documents/3/payloads/response/0",
                    "type": "object",
                    "properties": {
                      "nullable": {
                        "id": "http://jsonschema.net/documents/3/payloads/response/0/nullable",
                        "type": "boolean"
                      },
                      "type": {
                        "id": "http://jsonschema.net/documents/3/payloads/response/0/type",
                        "type": "string"
                      },
                      "collection": {
                        "id": "http://jsonschema.net/documents/3/payloads/response/0/collection",
                        "type": "boolean"
                      },
                      "properties": {
                        "id": "http://jsonschema.net/documents/3/payloads/response/0/properties",
                        "type": "array",
                        "items": [
                          {
                            "id": "http://jsonschema.net/documents/3/payloads/response/0/properties/0",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/3/payloads/response/0/properties/0/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/3/payloads/response/0/properties/0/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/3/payloads/response/0/properties/0/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/3/payloads/response/0/properties/1",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/3/payloads/response/0/properties/1/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/3/payloads/response/0/properties/1/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/3/payloads/response/0/properties/1/type",
                                "type": "string"
                              }
                            }
                          }
                        ]
                      }
                    }
                  }
                }
              }
            },
            "messages": {
              "id": "http://jsonschema.net/documents/3/messages",
              "type": "array",
              "items": [
                {
                  "id": "http://jsonschema.net/documents/3/messages/0",
                  "type": "object",
                  "properties": {
                    "status": {
                      "id": "http://jsonschema.net/documents/3/messages/0/status",
                      "type": "integer"
                    },
                    "message": {
                      "id": "http://jsonschema.net/documents/3/messages/0/message",
                      "type": "string"
                    },
                    "success": {
                      "id": "http://jsonschema.net/documents/3/messages/0/success",
                      "type": "boolean"
                    }
                  }
                },
                {
                  "id": "http://jsonschema.net/documents/3/messages/1",
                  "type": "object",
                  "properties": {
                    "status": {
                      "id": "http://jsonschema.net/documents/3/messages/1/status",
                      "type": "integer"
                    },
                    "message": {
                      "id": "http://jsonschema.net/documents/3/messages/1/message",
                      "type": "string"
                    },
                    "success": {
                      "id": "http://jsonschema.net/documents/3/messages/1/success",
                      "type": "boolean"
                    }
                  }
                },
                {
                  "id": "http://jsonschema.net/documents/3/messages/2",
                  "type": "object",
                  "properties": {
                    "status": {
                      "id": "http://jsonschema.net/documents/3/messages/2/status",
                      "type": "integer"
                    },
                    "message": {
                      "id": "http://jsonschema.net/documents/3/messages/2/message",
                      "type": "string"
                    },
                    "success": {
                      "id": "http://jsonschema.net/documents/3/messages/2/success",
                      "type": "boolean"
                    }
                  }
                },
                {
                  "id": "http://jsonschema.net/documents/3/messages/3",
                  "type": "object",
                  "properties": {
                    "status": {
                      "id": "http://jsonschema.net/documents/3/messages/3/status",
                      "type": "integer"
                    },
                    "message": {
                      "id": "http://jsonschema.net/documents/3/messages/3/message",
                      "type": "string"
                    },
                    "success": {
                      "id": "http://jsonschema.net/documents/3/messages/3/success",
                      "type": "boolean"
                    }
                  }
                }
              ]
            }
          }
        },
        {
          "id": "http://jsonschema.net/documents/4",
          "type": "object",
          "properties": {
            "httpMethod": {
              "id": "http://jsonschema.net/documents/4/httpMethod",
              "type": "string"
            },
            "name": {
              "id": "http://jsonschema.net/documents/4/name",
              "type": "string"
            },
            "path": {
              "id": "http://jsonschema.net/documents/4/path",
              "type": "string"
            },
            "description": {
              "id": "http://jsonschema.net/documents/4/description",
              "type": "string"
            },
            "consumes": {
              "id": "http://jsonschema.net/documents/4/consumes",
              "type": "array",
              "items": {
                "id": "http://jsonschema.net/documents/4/consumes/0",
                "type": "string"
              }
            },
            "produces": {
              "id": "http://jsonschema.net/documents/4/produces",
              "type": "array",
              "items": {
                "id": "http://jsonschema.net/documents/4/produces/0",
                "type": "string"
              }
            },
            "parameters": {
              "id": "http://jsonschema.net/documents/4/parameters",
              "type": "object",
              "properties": {
                "path": {
                  "id": "http://jsonschema.net/documents/4/parameters/path",
                  "type": "array",
                  "items": []
                },
                "form": {
                  "id": "http://jsonschema.net/documents/4/parameters/form",
                  "type": "array",
                  "items": []
                },
                "query": {
                  "id": "http://jsonschema.net/documents/4/parameters/query",
                  "type": "array",
                  "items": []
                },
                "header": {
                  "id": "http://jsonschema.net/documents/4/parameters/header",
                  "type": "array",
                  "items": []
                }
              }
            },
            "payloads": {
              "id": "http://jsonschema.net/documents/4/payloads",
              "type": "object",
              "properties": {
                "request": {
                  "id": "http://jsonschema.net/documents/4/payloads/request",
                  "type": "array",
                  "items": {
                    "id": "http://jsonschema.net/documents/4/payloads/request/0",
                    "type": "object",
                    "properties": {
                      "nullable": {
                        "id": "http://jsonschema.net/documents/4/payloads/request/0/nullable",
                        "type": "boolean"
                      },
                      "constraints": {
                        "id": "http://jsonschema.net/documents/4/payloads/request/0/constraints",
                        "type": "array",
                        "items": {
                          "id": "http://jsonschema.net/documents/4/payloads/request/0/constraints/0",
                          "type": "object",
                          "properties": {
                            "constraint": {
                              "id": "http://jsonschema.net/documents/4/payloads/request/0/constraints/0/constraint",
                              "type": "string"
                            },
                            "type": {
                              "id": "http://jsonschema.net/documents/4/payloads/request/0/constraints/0/type",
                              "type": "string"
                            }
                          }
                        }
                      },
                      "type": {
                        "id": "http://jsonschema.net/documents/4/payloads/request/0/type",
                        "type": "string"
                      },
                      "collection": {
                        "id": "http://jsonschema.net/documents/4/payloads/request/0/collection",
                        "type": "boolean"
                      },
                      "properties": {
                        "id": "http://jsonschema.net/documents/4/payloads/request/0/properties",
                        "type": "array",
                        "items": [
                          {
                            "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/0",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/0/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/0/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/0/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/1",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/1/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/1/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/1/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/2",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/2/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/2/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/2/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/3",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/3/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/3/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/3/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/4",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/4/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/4/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/4/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/5",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/5/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/5/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/4/payloads/request/0/properties/5/type",
                                "type": "string"
                              }
                            }
                          }
                        ]
                      }
                    }
                  }
                },
                "response": {
                  "id": "http://jsonschema.net/documents/4/payloads/response",
                  "type": "array",
                  "items": {
                    "id": "http://jsonschema.net/documents/4/payloads/response/0",
                    "type": "object",
                    "properties": {
                      "nullable": {
                        "id": "http://jsonschema.net/documents/4/payloads/response/0/nullable",
                        "type": "boolean"
                      },
                      "type": {
                        "id": "http://jsonschema.net/documents/4/payloads/response/0/type",
                        "type": "string"
                      },
                      "collection": {
                        "id": "http://jsonschema.net/documents/4/payloads/response/0/collection",
                        "type": "boolean"
                      },
                      "properties": {
                        "id": "http://jsonschema.net/documents/4/payloads/response/0/properties",
                        "type": "array",
                        "items": [
                          {
                            "id": "http://jsonschema.net/documents/4/payloads/response/0/properties/0",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/4/payloads/response/0/properties/0/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/4/payloads/response/0/properties/0/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/4/payloads/response/0/properties/0/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/4/payloads/response/0/properties/1",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/4/payloads/response/0/properties/1/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/4/payloads/response/0/properties/1/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/4/payloads/response/0/properties/1/type",
                                "type": "string"
                              }
                            }
                          }
                        ]
                      }
                    }
                  }
                }
              }
            },
            "messages": {
              "id": "http://jsonschema.net/documents/4/messages",
              "type": "array",
              "items": [
                {
                  "id": "http://jsonschema.net/documents/4/messages/0",
                  "type": "object",
                  "properties": {
                    "status": {
                      "id": "http://jsonschema.net/documents/4/messages/0/status",
                      "type": "integer"
                    },
                    "message": {
                      "id": "http://jsonschema.net/documents/4/messages/0/message",
                      "type": "string"
                    },
                    "success": {
                      "id": "http://jsonschema.net/documents/4/messages/0/success",
                      "type": "boolean"
                    }
                  }
                },
                {
                  "id": "http://jsonschema.net/documents/4/messages/1",
                  "type": "object",
                  "properties": {
                    "status": {
                      "id": "http://jsonschema.net/documents/4/messages/1/status",
                      "type": "integer"
                    },
                    "message": {
                      "id": "http://jsonschema.net/documents/4/messages/1/message",
                      "type": "string"
                    },
                    "success": {
                      "id": "http://jsonschema.net/documents/4/messages/1/success",
                      "type": "boolean"
                    }
                  }
                }
              ]
            }
          }
        },
        {
          "id": "http://jsonschema.net/documents/5",
          "type": "object",
          "properties": {
            "httpMethod": {
              "id": "http://jsonschema.net/documents/5/httpMethod",
              "type": "string"
            },
            "name": {
              "id": "http://jsonschema.net/documents/5/name",
              "type": "string"
            },
            "path": {
              "id": "http://jsonschema.net/documents/5/path",
              "type": "string"
            },
            "description": {
              "id": "http://jsonschema.net/documents/5/description",
              "type": "string"
            },
            "consumes": {
              "id": "http://jsonschema.net/documents/5/consumes",
              "type": "array",
              "items": {
                "id": "http://jsonschema.net/documents/5/consumes/0",
                "type": "string"
              }
            },
            "produces": {
              "id": "http://jsonschema.net/documents/5/produces",
              "type": "array",
              "items": {
                "id": "http://jsonschema.net/documents/5/produces/0",
                "type": "string"
              }
            },
            "parameters": {
              "id": "http://jsonschema.net/documents/5/parameters",
              "type": "object",
              "properties": {
                "path": {
                  "id": "http://jsonschema.net/documents/5/parameters/path",
                  "type": "array",
                  "items": []
                },
                "form": {
                  "id": "http://jsonschema.net/documents/5/parameters/form",
                  "type": "array",
                  "items": []
                },
                "query": {
                  "id": "http://jsonschema.net/documents/5/parameters/query",
                  "type": "array",
                  "items": []
                },
                "header": {
                  "id": "http://jsonschema.net/documents/5/parameters/header",
                  "type": "array",
                  "items": []
                }
              }
            },
            "payloads": {
              "id": "http://jsonschema.net/documents/5/payloads",
              "type": "object",
              "properties": {
                "request": {
                  "id": "http://jsonschema.net/documents/5/payloads/request",
                  "type": "array",
                  "items": {
                    "id": "http://jsonschema.net/documents/5/payloads/request/0",
                    "type": "object",
                    "properties": {
                      "nullable": {
                        "id": "http://jsonschema.net/documents/5/payloads/request/0/nullable",
                        "type": "boolean"
                      },
                      "constraints": {
                        "id": "http://jsonschema.net/documents/5/payloads/request/0/constraints",
                        "type": "array",
                        "items": {
                          "id": "http://jsonschema.net/documents/5/payloads/request/0/constraints/0",
                          "type": "object",
                          "properties": {
                            "constraint": {
                              "id": "http://jsonschema.net/documents/5/payloads/request/0/constraints/0/constraint",
                              "type": "string"
                            },
                            "type": {
                              "id": "http://jsonschema.net/documents/5/payloads/request/0/constraints/0/type",
                              "type": "string"
                            }
                          }
                        }
                      },
                      "type": {
                        "id": "http://jsonschema.net/documents/5/payloads/request/0/type",
                        "type": "string"
                      },
                      "collection": {
                        "id": "http://jsonschema.net/documents/5/payloads/request/0/collection",
                        "type": "boolean"
                      },
                      "properties": {
                        "id": "http://jsonschema.net/documents/5/payloads/request/0/properties",
                        "type": "array",
                        "items": [
                          {
                            "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/0",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/0/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/0/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/0/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/1",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/1/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/1/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/1/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/2",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/2/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/2/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/2/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/3",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/3/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/3/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/3/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/4",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/4/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/4/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/4/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/5",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/5/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/5/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/5/payloads/request/0/properties/5/type",
                                "type": "string"
                              }
                            }
                          }
                        ]
                      }
                    }
                  }
                },
                "response": {
                  "id": "http://jsonschema.net/documents/5/payloads/response",
                  "type": "array",
                  "items": {
                    "id": "http://jsonschema.net/documents/5/payloads/response/0",
                    "type": "object",
                    "properties": {
                      "nullable": {
                        "id": "http://jsonschema.net/documents/5/payloads/response/0/nullable",
                        "type": "boolean"
                      },
                      "type": {
                        "id": "http://jsonschema.net/documents/5/payloads/response/0/type",
                        "type": "string"
                      },
                      "collection": {
                        "id": "http://jsonschema.net/documents/5/payloads/response/0/collection",
                        "type": "boolean"
                      },
                      "properties": {
                        "id": "http://jsonschema.net/documents/5/payloads/response/0/properties",
                        "type": "array",
                        "items": [
                          {
                            "id": "http://jsonschema.net/documents/5/payloads/response/0/properties/0",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/5/payloads/response/0/properties/0/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/5/payloads/response/0/properties/0/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/5/payloads/response/0/properties/0/type",
                                "type": "string"
                              }
                            }
                          },
                          {
                            "id": "http://jsonschema.net/documents/5/payloads/response/0/properties/1",
                            "type": "object",
                            "properties": {
                              "name": {
                                "id": "http://jsonschema.net/documents/5/payloads/response/0/properties/1/name",
                                "type": "string"
                              },
                              "nullable": {
                                "id": "http://jsonschema.net/documents/5/payloads/response/0/properties/1/nullable",
                                "type": "boolean"
                              },
                              "type": {
                                "id": "http://jsonschema.net/documents/5/payloads/response/0/properties/1/type",
                                "type": "string"
                              }
                            }
                          }
                        ]
                      }
                    }
                  }
                }
              }
            },
            "messages": {
              "id": "http://jsonschema.net/documents/5/messages",
              "type": "array",
              "items": [
                {
                  "id": "http://jsonschema.net/documents/5/messages/0",
                  "type": "object",
                  "properties": {
                    "status": {
                      "id": "http://jsonschema.net/documents/5/messages/0/status",
                      "type": "integer"
                    },
                    "message": {
                      "id": "http://jsonschema.net/documents/5/messages/0/message",
                      "type": "string"
                    },
                    "success": {
                      "id": "http://jsonschema.net/documents/5/messages/0/success",
                      "type": "boolean"
                    }
                  }
                },
                {
                  "id": "http://jsonschema.net/documents/5/messages/1",
                  "type": "object",
                  "properties": {
                    "status": {
                      "id": "http://jsonschema.net/documents/5/messages/1/status",
                      "type": "integer"
                    },
                    "message": {
                      "id": "http://jsonschema.net/documents/5/messages/1/message",
                      "type": "string"
                    },
                    "success": {
                      "id": "http://jsonschema.net/documents/5/messages/1/success",
                      "type": "boolean"
                    }
                  }
                }
              ]
            }
          }
        }
      ]
    },
    "updateTimestamp": {
      "id": "http://jsonschema.net/updateTimestamp",
      "type": "integer"
    },
    "updater": {
      "id": "http://jsonschema.net/updater",
      "type": "string"
    }
  },
  "required": [
    "version",
    "environments",
    "documents",
    "updateTimestamp",
    "updater"
  ]
}
```