---
title: "HomeLab Monitoring"
tags: ["opentelemetry", "victoriametrics", "grafana", "k3s", "kubernetes", "monitoring", "homelab"]
slug: "homelab-monitoring"
summary: "Replace kube-prometheus stack with OpenTelemetry, VictoriaMetrics, and Grafana for the home k3s cluster."
status: "planned"
---

# HomeLab Monitoring

## Problem

The home k3s cluster currently relies on kube-prometheus stack, which is built for enterprise-scale environments. For a non-enterprise home cluster it is overkill: it ships a large, rigid bundle of exporters and dashboards, and it does not handle long-term storage retention well. Keeping meaningful metric history requires constant tuning of retention windows and storage limits that do not fit a small home cluster.

## Intended future post

A post documenting the replacement of kube-prometheus stack with a lightweight, composable stack:

- **OpenTelemetry Collector** - a single ingestion point for signals (metrics, logs) from the cluster and its workloads.
- **VictoriaMetrics** - long-term metric storage with `vmalert` for alerting, replacing the Prometheus + Alertmanager pair.
- **Grafana** - visualization and dashboards over the VictoriaMetrics data source.

The post will cover the motivation for the change, the deployment of each component on k3s, and how the pieces fit together as a monitoring pipeline.
