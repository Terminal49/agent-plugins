{
  "id": "88888888-8888-4888-8888-888888888888",
  "container_number": "TGBU1234567",
  "status": "On Ship",
  "events": {
    "count": 3,
    "timeline": [
      {
        "event": "container.transport.vessel_loaded",
        "timestamp": "2026-09-08T08:00:00+08:00",
        "reported_at": "2026-09-08T08:00:00+08:00",
        "value": null,
        "data_source": "shipping_line",
        "invalidated_at": null,
        "vessel_id": null,
        "location": {
          "name": "Shanghai, China"
        }
      },
      {
        "event": "container.transport.estimated.vessel_arrived",
        "timestamp": "2026-09-17T08:00:00-07:00",
        "reported_at": "2026-09-08T09:00:00+08:00",
        "value": null,
        "data_source": "shipping_line",
        "invalidated_at": null,
        "vessel_id": null,
        "location": {
          "name": "Long Beach, CA"
        },
        "voyage_number": "ORIGINAL01E"
      },
      {
        "event": "container.transport.estimated.vessel_arrived",
        "timestamp": "2026-09-21T08:00:00-07:00",
        "reported_at": "2026-09-10T06:00:00Z",
        "value": "rolled_to_next_sailing",
        "data_source": "shipping_line",
        "invalidated_at": null,
        "vessel_id": null,
        "location": {
          "name": "Long Beach, CA"
        },
        "voyage_number": "NEXT02E"
      }
    ]
  }
}
