Write-through: data is written in cache & DB; I/O completion is confirmed only when data is written in both places; order of writing (to db or cache first) doesn't matter.

Write-around: data is written in DB only; I/O completion is confirmed when data is written in DB

Write-back: data is written in cache first; I/O completion is confirmed when data is written in cache; data is written to DB asynchronously (background job) and does not block the request from being processed