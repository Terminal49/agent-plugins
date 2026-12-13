{
  "id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
  "container_number": "MEDU1010101",
  "status": "Picked up",
  "location": {
    "current_location": "Fixture Terminal B",
    "available_for_pickup": false,
    "availability_known": true
  },
  "pod_terminal": {
    "name": "Fixture Terminal B"
  },
  "demurrage": {
    "holds_at_pod_terminal": []
  },
  "events": {
    "count": 2,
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
          "name": "Fixture Terminal B"
        }
      },
      {
        "event": "container.transport.full_out",
        "timestamp": "2026-09-11T14:30:00-07:00",
        "reported_at": "2026-09-11T14:30:00-07:00",
        "value": null,
        "data_source": "shipping_line",
        "invalidated_at": null,
        "vessel_id": null,
        "location": {
          "name": "Fixture Terminal B"
        }
      }
    ]
  }
}
