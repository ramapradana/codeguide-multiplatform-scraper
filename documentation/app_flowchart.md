flowchart TD
    Start[User submits job form]
    Start --> AuthCheck{User authenticated}
    AuthCheck -->|yes| Validate{Validate request body}
    AuthCheck -->|no| AuthError[Return auth error]
    Validate -->|valid| CreateRecord[Create ScrapeJob with status pending]
    Validate -->|invalid| ValidationError[Return validation error]
    CreateRecord --> Enqueue[Add job to scrapingQueue]
    Enqueue --> Worker[Worker picks job]
    Worker --> UpdateRunning[Update job status to running]
    UpdateRunning --> Scraping[Perform scraping and collect data]
    Scraping --> PersistResults[Save ScrapeResult records]
    PersistResults --> UpdateProgress[Update progress and tokens consumed]
    UpdateProgress --> Completed{Scraping complete?}
    Completed -->|no| Worker
    Completed -->|yes| UpdateComplete[Set status to completed]
    UpdateComplete --> Billing[Process usage billing via Stripe]
    UpdateComplete --> Dashboard[Frontend polls job status via API]