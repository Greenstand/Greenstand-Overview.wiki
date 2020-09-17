Our primary cloud is Digital Ocean.  We also use select services in AWS for features needing global accessbility.

# Digital Ocean Cloud Segment

## Infrastructure and Deployment

Container-Orchestration: Kubernetes

Containerization: Docker

Deployment Language: Ansible

Infrastructure Language: Terraform

## Application Platform

### Services

Database: postgres w/ postGIS

Job Runner: Apache Airflow

Queues: RabbitMQ



### Quality of Service

Logging: ELK Stack

Alerting: Sentry.io

Monitoring: prometheus


### Recovery

Database Backups: ? 
(currently just use DO managed backups, not good enough long term)


# AWS Cloud Segment

Simple Queue Service

S3

Cloudfront CDN




