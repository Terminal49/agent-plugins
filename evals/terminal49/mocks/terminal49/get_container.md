{
  "id": "{{input.id}}",
  "container_number": "TGBU1234567",
  "status": "At Terminal",
  "location": {
    "current_location": "Port of Los Angeles",
    "available_for_pickup": false,
    "availability_known": true
  },
  "pod_terminal": {
    "name": "Fixture Terminal A"
  },
  "demurrage": {
    "holds_at_pod_terminal": [
      {
        "type": "customs",
        "active": true
      }
    ],
    "pickup_lfd": "2026-09-14",
    "days_until_lfd": 2
  },
  "as_of": "2026-09-12T00:00:00-07:00",
  "events": {
    "count": 1,
    "timeline": [
      {
        "event": "container.transport.vessel_discharged",
        "timestamp": "2026-09-10T10:00:00-07:00",
        "reported_at": "2026-09-10T10:00:00-07:00",
        "value": null,
        "data_source": "shipping_line",
        "invalidated_at": null,
        "vessel_id": null,
        "location": {
          "name": "Port of Los Angeles"
        }
      }
    ]
  }
}
