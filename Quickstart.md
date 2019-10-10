# Quickstart

``` csharp


MockServerSetup.Expectations
                                             .OnHandling(HttpMethod.Delete,
                                                         request =>
                                                             request
                                                                .WithPath("post")
                                                                .EnableEncryption()
                                                                .KeepConnectionAlive()
                                              )
                                             .RespondWith(HttpStatusCode.Accepted,
                                                          response => response
                                                             .WithBody(content => content.WithJson(""))
                                              )
                                             .And
                                             .OnHandling(HttpMethod.Delete,
                                                         request =>
                                                             request
                                                                .WithPath("post")
                                                                .EnableEncryption()
                                                                .KeepConnectionAlive()
                                              )
                                             .RespondWith(HttpStatusCode.Accepted,
                                                          response => response
                                                             .WithBody(content => content.WithJson(""))
                                              ).Setup();

```