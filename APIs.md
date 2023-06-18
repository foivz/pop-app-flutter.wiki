Web-application: [https://cortex.foi.hr/pop/app](https://cortex.foi.hr/pop/app)

Web-service: [https://cortex.foi.hr/pop/api/v1](https://cortex.foi.hr/pop/api/v1)

Thunder Client configuration for accessing APIs: 
`thunder-collection_POP.json`: 
```
{
    "client": "Thunder Client",
    "collectionName": "POP",
    "dateExported": "2023-06-18T18:15:34.427Z",
    "version": "1.1",
    "folders": [],
    "requests": [
        {
            "_id": "febd16d2-212e-46b6-96ff-c2a92dcedc0c",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Login User",
            "url": "https://cortex.foi.hr/pop/api/v1/login.php",
            "method": "POST",
            "sortNum": 2500,
            "created": "2023-05-26T22:38:50.596Z",
            "modified": "2023-06-12T22:47:58.963Z",
            "headers": [
                {
                    "name": "User-Agent",
                    "value": "Thunder Client (https://www.thunderclient.com)",
                    "isDisabled": true
                }
            ],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "KorisnickoIme",
                        "value": "zstapic"
                    },
                    {
                        "name": "Lozinka",
                        "value": "test123"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "4aff3454-9227-42fc-a3b6-f69a8b4fb735",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Register User",
            "url": "https://cortex.foi.hr/pop/api/v1/registracija.php",
            "method": "POST",
            "sortNum": 3750,
            "created": "2023-05-26T22:38:50.597Z",
            "modified": "2023-05-27T23:10:46.936Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Ime",
                        "value": "Test User"
                    },
                    {
                        "name": "Prezime",
                        "value": "Tester"
                    },
                    {
                        "name": "Lozinka",
                        "value": "test123"
                    },
                    {
                        "name": "Email",
                        "value": "no@store.hr"
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "nostoro"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "8dfee323-1a8c-4e6a-8866-449da0971897",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Assign a Role to a User",
            "url": "https://cortex.foi.hr/pop/api/v1/korisnici.php",
            "method": "POST",
            "sortNum": 4375,
            "created": "2023-05-27T00:28:59.999Z",
            "modified": "2023-05-27T01:12:26.342Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": "cg1ps2jFhnqaPs9spvGCNNisbX9RzjcbjQ2OL4vMq6mvoZnlCih8c6gbBwbP0Pnq/NZ1ZZo+lB4UPEBN5vKJxIC9KKo2cAZ1MCxp88GUtMRe5vnRWuXTDiZ14pT3m8dsaRdobiGUiNIRD/EOIfk1v5pF2oLZ95CK03QMiz9aROo="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "benten"
                    },
                    {
                        "name": "SETOWNROLE",
                        "value": "true"
                    },
                    {
                        "name": "RoleId",
                        "value": "1"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "66944317-aa53-4e8c-b75e-023e7a832c34",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Get Products For Seller",
            "url": "https://cortex.foi.hr/pop/api/v1/proizvodi.php",
            "method": "POST",
            "sortNum": 5000,
            "created": "2023-05-26T22:38:50.599Z",
            "modified": "2023-06-08T20:12:59.701Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Readall",
                        "value": "True"
                    },
                    {
                        "name": "Token",
                        "value": "6zKY9wolAic7MTPA4IKmeTJ3XX+ht60xev5mkWfw7shjGcHBV4w5TlBXVSl+1mix6oCDFK15Pb9IDARR3zpFMQnyhYfyD4GlL+1oq63k30cRoOZKr+kpppVaPNm1gj6vaYuhebZ5X7ys/jZfzZHTtIEEvf1PpmUlHFK6NvRO5k8="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "mmatijevi_test"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "a8f55d67-0016-4201-8a72-8c8b7aeb3ccb",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Get Products For Buyer",
            "url": "https://cortex.foi.hr/pop/api/v1/proizvodi.php",
            "method": "POST",
            "sortNum": 15000,
            "created": "2023-05-26T22:38:50.600Z",
            "modified": "2023-06-07T09:56:58.666Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "ReadallBuyer",
                        "value": "True"
                    },
                    {
                        "name": "Token",
                        "value": "GS5YsZ+OeqlI4C0pjrqydh2XUeofOM2PDzOBP+w4rJjCdnVlB8JY1vx+WE793WcYeOnus72hDQs2idFdiinSWMC3Kq+lUBpwjNvod+5wLpC9YUkn1RqHnlLXzuIw91t1G6ppK7dbINCPnnxw6ogBPW/MdpFsonVPs0Z9eKjzQDc="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "zstapic"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "1e82efd0-1f89-4fe3-930e-03877cf4734a",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Add New Product Without Image",
            "url": "https://cortex.foi.hr/pop/api/v1/proizvodi.php",
            "method": "POST",
            "sortNum": 25000,
            "created": "2023-05-26T22:38:50.601Z",
            "modified": "2023-05-26T22:38:50.601Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "ReadallBuyer",
                        "value": "True"
                    },
                    {
                        "name": "Token",
                        "value": "FMoxpF8ei3zqEQobmQWNCAKKj8XoxgipQKgGrISSZT7gQlnq7sSeRqAcoxCeEzIsUhvywjUeP3LsT78W7IoRlguNiTo9xRYKyFJmqCdWVwsAoylFqvTuH1A07Oeaj7muXjSELe618ZQx15ik02SZLeq3vd1xHoPU4/sL/wNiMIs="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "test_user23"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "fae330a6-f644-4f98-9695-4b2eabafd6a4",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Edit Product Without Image",
            "url": "https://cortex.foi.hr/pop/api/v1/proizvodi.php",
            "method": "POST",
            "sortNum": 30000,
            "created": "2023-05-26T22:38:50.602Z",
            "modified": "2023-05-26T22:38:50.602Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "ReadallBuyer",
                        "value": "True"
                    },
                    {
                        "name": "Token",
                        "value": "FMoxpF8ei3zqEQobmQWNCAKKj8XoxgipQKgGrISSZT7gQlnq7sSeRqAcoxCeEzIsUhvywjUeP3LsT78W7IoRlguNiTo9xRYKyFJmqCdWVwsAoylFqvTuH1A07Oeaj7muXjSELe618ZQx15ik02SZLeq3vd1xHoPU4/sL/wNiMIs="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "test_user23"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "91c92f94-31c9-4108-9537-b844b8ff02c6",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Delete Product",
            "url": "https://cortex.foi.hr/pop/api/v1/proizvodi.php",
            "method": "POST",
            "sortNum": 45000,
            "created": "2023-05-26T22:38:50.603Z",
            "modified": "2023-05-26T22:38:50.603Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Id",
                        "value": ""
                    },
                    {
                        "name": "Token",
                        "value": "FMoxpF8ei3zqEQobmQWNCAKKj8XoxgipQKgGrISSZT7gQlnq7sSeRqAcoxCeEzIsUhvywjUeP3LsT78W7IoRlguNiTo9xRYKyFJmqCdWVwsAoylFqvTuH1A07Oeaj7muXjSELe618ZQx15ik02SZLeq3vd1xHoPU4/sL/wNiMIs="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "test_user23"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "e8da62d1-fd06-49d5-b681-1396097fca85",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Add Package",
            "url": "https://cortex.foi.hr/pop/api/v1/paketi.php",
            "method": "POST",
            "sortNum": 55000,
            "created": "2023-05-26T22:38:50.605Z",
            "modified": "2023-05-26T22:38:50.605Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": ""
                    },
                    {
                        "name": "ADD",
                        "value": "True"
                    },
                    {
                        "name": "Naziv ",
                        "value": ""
                    },
                    {
                        "name": "Opis",
                        "value": ""
                    },
                    {
                        "name": "Popust ",
                        "value": ""
                    },
                    {
                        "name": "KorisnickoIme ",
                        "value": ""
                    },
                    {
                        "name": "KolicinaPaketa",
                        "value": ""
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "68dda61f-5703-42ed-830c-b090357931c0",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Get All Packages",
            "url": "https://cortex.foi.hr/pop/api/v1/paketi.php",
            "method": "POST",
            "sortNum": 65000,
            "created": "2023-05-26T22:38:50.606Z",
            "modified": "2023-06-08T20:24:58.391Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": "6zKY9wolAic7MTPA4IKmeTJ3XX+ht60xev5mkWfw7shjGcHBV4w5TlBXVSl+1mix6oCDFK15Pb9IDARR3zpFMQnyhYfyD4GlL+1oq63k30cRoOZKr+kpppVaPNm1gj6vaYuhebZ5X7ys/jZfzZHTtIEEvf1PpmUlHFK6NvRO5k8="
                    },
                    {
                        "name": "GET",
                        "value": "True"
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "mmatijevi_test"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "54a98143-8cad-494e-8303-e3f1d3fd31c4",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Get All Packages For Buyer",
            "url": "https://cortex.foi.hr/pop/api/v1/paketi.php",
            "method": "POST",
            "sortNum": 75000,
            "created": "2023-05-26T22:38:50.607Z",
            "modified": "2023-05-26T22:38:50.607Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "ReadallBuyer",
                        "value": ""
                    },
                    {
                        "name": "Token",
                        "value": ""
                    },
                    {
                        "name": "GET",
                        "value": "True"
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "test_user23"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "58a6e58b-4adf-4840-a26d-2aaa7a6b9e2e",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Delete Package",
            "url": "https://cortex.foi.hr/pop/api/v1/paketi.php",
            "method": "POST",
            "sortNum": 85000,
            "created": "2023-05-26T22:38:50.608Z",
            "modified": "2023-06-09T17:52:31.429Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Id",
                        "value": "804"
                    },
                    {
                        "name": "Token",
                        "value": "mJU959zcd7D5/FCvECfCZBZWGz9VRUWzP9vbdMp4JCPqDhLogXRm1fti04Oqx4w+g9mET+t9gB0s/4xDAabYVEuDUP1aAsfEHnyMzlMr4GDkVCC6XYpaXS3pEjfa4AjenFw1Qd2OfFUajn7hXoiYopnE7FT0x8Jws5/GzQdXx/k="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "mmatijevi_test"
                    },
                    {
                        "name": "DELETE",
                        "value": "True"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "89eb236d-55a1-4bec-a9c0-c7dec0574562",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Update Package",
            "url": "https://cortex.foi.hr/pop/api/v1/paketi.php",
            "method": "POST",
            "sortNum": 95000,
            "created": "2023-05-26T22:38:50.609Z",
            "modified": "2023-05-26T22:38:50.609Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Id",
                        "value": ""
                    },
                    {
                        "name": "Token",
                        "value": "FMoxpF8ei3zqEQobmQWNCAKKj8XoxgipQKgGrISSZT7gQlnq7sSeRqAcoxCeEzIsUhvywjUeP3LsT78W7IoRlguNiTo9xRYKyFJmqCdWVwsAoylFqvTuH1A07Oeaj7muXjSELe618ZQx15ik02SZLeq3vd1xHoPU4/sL/wNiMIs="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "test_user23"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "df61f9ec-836a-4c56-afcd-fc444031a832",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Get One Package",
            "url": "https://cortex.foi.hr/pop/api/v1/paketi.php",
            "method": "POST",
            "sortNum": 105000,
            "created": "2023-05-26T22:38:50.610Z",
            "modified": "2023-05-26T22:38:50.610Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Id",
                        "value": ""
                    },
                    {
                        "name": "Token",
                        "value": "FMoxpF8ei3zqEQobmQWNCAKKj8XoxgipQKgGrISSZT7gQlnq7sSeRqAcoxCeEzIsUhvywjUeP3LsT78W7IoRlguNiTo9xRYKyFJmqCdWVwsAoylFqvTuH1A07Oeaj7muXjSELe618ZQx15ik02SZLeq3vd1xHoPU4/sL/wNiMIs="
                    },
                    {
                        "name": "GETONE",
                        "value": "True"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "985fbacb-22df-4ea9-b5ab-faa5219d775b",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Add To Package",
            "url": "https://cortex.foi.hr/pop/api/v1/paketi.php",
            "method": "POST",
            "sortNum": 115000,
            "created": "2023-05-26T22:38:50.611Z",
            "modified": "2023-05-26T22:38:50.611Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Id",
                        "value": ""
                    },
                    {
                        "name": "Token",
                        "value": "FMoxpF8ei3zqEQobmQWNCAKKj8XoxgipQKgGrISSZT7gQlnq7sSeRqAcoxCeEzIsUhvywjUeP3LsT78W7IoRlguNiTo9xRYKyFJmqCdWVwsAoylFqvTuH1A07Oeaj7muXjSELe618ZQx15ik02SZLeq3vd1xHoPU4/sL/wNiMIs="
                    },
                    {
                        "name": "GETONE",
                        "value": "True"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "ea451924-d334-4d54-8fb5-3661de260dae",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Get Wallet Balance Client",
            "url": "https://cortex.foi.hr/pop/api/v1/novcanik.php",
            "method": "POST",
            "sortNum": 125000,
            "created": "2023-05-26T22:38:50.612Z",
            "modified": "2023-06-03T22:28:46.961Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": "TbKLT/N5YjADCBwTzDjA+W6B4AxHmOpbneNtDuGvOI6StQBsFbR6zCKoS9rk4e/zxPu5U0uLsx1Gd5m11DtJteo6aXzEe64m96d8VwmC92xPglVyJyU4FZw0L5Uag89nPRwWN2h/ITU9Ay3ETy57yB8Nx3K31HxVS1LKwFIY4dM="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "zstapic"
                    },
                    {
                        "name": "GETCLIENT",
                        "value": "True"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "fd2f063a-71d1-4ff7-8003-71aced41af2d",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Get Wallet Balance Store",
            "url": "https://cortex.foi.hr/pop/api/v1/novcanik.php",
            "method": "POST",
            "sortNum": 135000,
            "created": "2023-05-26T22:38:50.613Z",
            "modified": "2023-06-03T22:21:06.383Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": "TbKLT/N5YjADCBwTzDjA+W6B4AxHmOpbneNtDuGvOI6StQBsFbR6zCKoS9rk4e/zxPu5U0uLsx1Gd5m11DtJteo6aXzEe64m96d8VwmC92xPglVyJyU4FZw0L5Uag89nPRwWN2h/ITU9Ay3ETy57yB8Nx3K31HxVS1LKwFIY4dM="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "zstapic"
                    },
                    {
                        "name": "GETSTORE",
                        "value": "True"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "2749de6a-95ae-4f0c-bb53-f3b446d204fd",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Get All Invoices",
            "url": "https://cortex.foi.hr/pop/api/v1/racuni.php",
            "method": "POST",
            "sortNum": 145000,
            "created": "2023-05-26T22:38:50.614Z",
            "modified": "2023-06-07T19:37:03.771Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": "XNvSm/fFwRoTwx5QrBC3xNeiQFbi7M/C0D/PXwx/O1dcZD0o8fkflR9g3WA28cN8vmXzaOjOwmz9blHpwLWNUWZwjAmKkXBBF1BrdKeC9jfcmiIO3j4p1oHIKIj/EF4i6tI+kibzSUMZeP/VY+3Au1LbvKNQkqUq9eTw9YOeKD4="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "dljubas"
                    },
                    {
                        "name": "Readall",
                        "value": "True"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "13b00b07-3177-4f73-8ad4-630ab61667ac",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Get One Invoice",
            "url": "https://cortex.foi.hr/pop/api/v1/racuni.php",
            "method": "POST",
            "sortNum": 155000,
            "created": "2023-05-26T22:38:50.615Z",
            "modified": "2023-05-26T22:38:50.615Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": ""
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "test_user23"
                    },
                    {
                        "name": "Readone",
                        "value": "True"
                    },
                    {
                        "name": "Id_Racuna",
                        "value": ""
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "d8fce14b-eef7-46d7-914a-0b343003eeb5",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Generate Invoice",
            "url": "https://cortex.foi.hr/pop/api/v1/racuni.php",
            "method": "POST",
            "sortNum": 165000,
            "created": "2023-05-26T22:38:50.616Z",
            "modified": "2023-06-11T17:37:45.751Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": "yaHqwz9u+Ja5iafljCnImei9Jx2ZragM0+Exr/cPj2qk7nGNHaC91igxtf5DhCX3MaU566gPYsrnHRFDUkecPb+LErZNJV//GeaY4cktDeGkk35tI93f+QuXfiyR4GAz2T1edVLO54E/9slpdAXw15MDE3PRg4OxpQazySsySbk="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "mmatijevi_test"
                    },
                    {
                        "name": "GENERATESALE",
                        "value": "True"
                    },
                    {
                        "name": "PopustRacuna",
                        "value": "50"
                    },
                    {
                        "name": "Itemi[0]",
                        "value": "859"
                    },
                    {
                        "name": "Itemi[1]",
                        "value": "858"
                    },
                    {
                        "name": "Kolicine[0]",
                        "value": "3"
                    },
                    {
                        "name": "Kolicine[1]",
                        "value": "8"
                    },
                    {
                        "name": "Itemi[2]",
                        "value": "883"
                    },
                    {
                        "name": "Kolicine[2]",
                        "value": "2"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "3d0490ff-daef-4609-86c7-dfdc15e4d926",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Finalize Invoice",
            "url": "https://cortex.foi.hr/pop/api/v1/racuni.php",
            "method": "POST",
            "sortNum": 175000,
            "created": "2023-05-26T22:38:50.617Z",
            "modified": "2023-06-11T17:50:21.186Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": "K4PyzGiQElUjFpcl42jcWVFAiPAEhzQLTc5AXkZ4qsFZ9rdAJpc27sZnDmXAJhiBK9qcmUUqg1Jy1L0mwuf+oZUd9MgFErnXTnbfG79F+VfAPyDeRetttBofD01SXxn8/x+1lS3jcDjEad8pegLUj/UHQAbpFyRcgMtB9F0lVGs="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "dljubas"
                    },
                    {
                        "name": "CONFIRMSALE",
                        "value": "True"
                    },
                    {
                        "name": "Id_Racuna",
                        "value": "2096"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "51a50546-7732-48ba-8696-64e2da908a3e",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Delete Invoice",
            "url": "https://cortex.foi.hr/pop/api/v1/racuni.php",
            "method": "POST",
            "sortNum": 185000,
            "created": "2023-05-26T22:38:50.618Z",
            "modified": "2023-05-26T22:38:50.618Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": ""
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "test_user23"
                    },
                    {
                        "name": "Readone",
                        "value": "True"
                    },
                    {
                        "name": "Id_Racuna",
                        "value": ""
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "8b29d7ec-1860-4bad-a8e1-c0a18f8342f0",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Create a Store",
            "url": "https://cortex.foi.hr/pop/api/v1/trgovine.php",
            "method": "POST",
            "sortNum": 195000,
            "created": "2023-05-26T22:38:50.619Z",
            "modified": "2023-05-27T00:27:06.997Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": "CcLFdW4PozSTrKxruxAWel1Nq8swlrxYqtzuf86CDHXXTwBsWv/BN2DOVgYDABA/GlPruub0reXq0ESVYO4ZHVCUo4gS5oxetdu8n2ubYB0sBzjxAl5OM4k6It1y+A61tR8EXduTO2CN2fd+WjQvj/JzqSxo+0s87bBHafSw1Ko="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "test_user1"
                    },
                    {
                        "name": "CREATESTORE",
                        "value": "true"
                    },
                    {
                        "name": "NazivTrgovine",
                        "value": "NovaTrgovina"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "c5649f51-0df9-4b8e-ab6d-3261beddf650",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Get All Stores",
            "url": "https://cortex.foi.hr/pop/api/v1/trgovine.php",
            "method": "POST",
            "sortNum": 205000,
            "created": "2023-05-26T22:38:50.620Z",
            "modified": "2023-05-27T00:22:52.517Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": "GJkqoB8tVxjJChqDFc0jpfqFIxEOpk9kPVVQxSYsXChsHEc8PeLtQIjZghB7JvoI2DLLhrhsfPCAsAzdYyZahvNhH7DTwzn3YONuYhBB3KMjzBgQDn4ZKlKg28Zf1bmHKvwsKnF42jSg1ipqLiwPyenJq/vkiKUN0dd0jz+yCV4="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "test_user1"
                    },
                    {
                        "name": "Readall",
                        "value": "True"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "cf65a2c3-2074-4daa-be43-9b09970e9c4e",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Get One Store Id",
            "url": "https://cortex.foi.hr/pop/api/v1/trgovine.php",
            "method": "POST",
            "sortNum": 210000,
            "created": "2023-05-26T22:38:50.621Z",
            "modified": "2023-05-26T22:38:50.621Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": "cdUoNg4nBoyjIvzfp74mUVTmnAHH87m0w/x3aDlVXxxekhcxj8dDMmsi8tu2uGpQiDeEuoX1vtLyjZACs7MwsWkgrtDYowzdoHJTD1F1F6cAUd0Dk9xRYDTQaCP9vbz1gwUE+eYdYwPQphS9WDQViGvRWETz8b8KG5BQB3+9RaA="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "test_user23"
                    },
                    {
                        "name": "Readall",
                        "value": "False"
                    },
                    {
                        "name": "StoreName",
                        "value": "Test"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "8daadab4-eebe-4b7d-b598-5a1911a5873d",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Assign a Store",
            "url": "https://cortex.foi.hr/pop/api/v1/trgovine.php",
            "method": "POST",
            "sortNum": 215000,
            "created": "2023-05-26T22:38:50.622Z",
            "modified": "2023-05-27T00:55:26.868Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": "cg1ps2jFhnqaPs9spvGCNNisbX9RzjcbjQ2OL4vMq6mvoZnlCih8c6gbBwbP0Pnq/NZ1ZZo+lB4UPEBN5vKJxIC9KKo2cAZ1MCxp88GUtMRe5vnRWuXTDiZ14pT3m8dsaRdobiGUiNIRD/EOIfk1v5pF2oLZ95CK03QMiz9aROo="
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "benten"
                    },
                    {
                        "name": "ASSIGNSTORESELF",
                        "value": "True"
                    },
                    {
                        "name": "Id_Trgovine",
                        "value": "230"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "4c974c60-98a8-40f6-8f21-5d0922419c1f",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Set Role",
            "url": "https://cortex.foi.hr/pop/api/v1/trgovine.php",
            "method": "POST",
            "sortNum": 225000,
            "created": "2023-05-26T22:38:50.623Z",
            "modified": "2023-05-26T22:38:50.623Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": ""
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "test_user23"
                    },
                    {
                        "name": "ASSIGNSTORESELF",
                        "value": "True"
                    }
                ]
            },
            "tests": []
        },
        {
            "_id": "5c57576d-485f-4df1-ad6f-2ce9a0eac749",
            "colId": "b9f8ec93-cb36-45f9-bf7b-f4f5147d56ec",
            "containerId": "",
            "name": "Finalize Invoice Code",
            "url": "https://cortex.foi.hr/pop/api/v1/trgovine.php",
            "method": "POST",
            "sortNum": 235000,
            "created": "2023-05-26T22:38:50.624Z",
            "modified": "2023-05-26T22:38:50.624Z",
            "headers": [],
            "params": [],
            "body": {
                "type": "formdata",
                "raw": "",
                "form": [
                    {
                        "name": "Token",
                        "value": ""
                    },
                    {
                        "name": "KorisnickoIme",
                        "value": "test_user23"
                    },
                    {
                        "name": "ASSIGNSTORESELF",
                        "value": "True"
                    }
                ]
            },
            "tests": []
        }
    ]
}
```