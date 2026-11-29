# Інтерфейси першої моделі

- `IAppAPI` передає запити з Web UI до сервісів. `ICatalog` підтримує пошук за назвою і тегом.
- `IRental` надає `submitRental`, `issueRental`, `returnItem` і `viewOwnRental`. `submitRental` перевіряє сесію й повертає підтверджену бронь або відмову.
- `IAvailability` читає доступність через `readAvailability(pointId, itemIds, dates)`. Якщо всі предмети доступні, `RentalService` викликає `reserve`, який окремою транзакцією звіряє тарифи й фіксує `Rental` та всі `RentalLine`.
- `IWorkshop` передає предмет у ремонт. `IWorkshopDispatch` передає `inventory_code` до `WorkshopService`.
- `IDataAccess` централізує читання й запис даних. `IRelationalDB` надає сховище й транзакції Data Access.
