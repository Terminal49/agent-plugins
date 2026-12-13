{
  "id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
  "container_number": "CMAU2020202",
  "status": "At Terminal",
  "location": {
    "current_location": "Fixture Terminal C",
    "available_for_pickup": false,
    "availability_known": true
  },
  "pod_terminal": {
    "name": "Fixture Terminal C"
  },
  "demurrage": {
    "holds_at_pod_terminal": [
      {
        "type": "customs",
        "active": false,
        "cleared_at": "2026-09-11T17:00:00-07:00"
      },
      {
        "type": "freight",
        "active": true
      }
    ]
  },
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
          "name": "Fixture Terminal C"
        }
      }
    ]
  }
}
