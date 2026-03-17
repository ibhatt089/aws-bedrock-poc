# aws-bedrock-poc

## Overview
This project implements a cost-optimized GenAI customer support system using Amazon Bedrock.

## Key Features
- Token optimization (pruning, compression)
- Dynamic model selection (Claude Haiku → Claude Sonnet → Claude Opus)
- Semantic caching (DynamoDB)
- Cost vs capability analysis
- Adaptive response sizing

## Architecture
┌─────────────────────┐     ┌─────────────────────┐     ┌─────────────────────┐
│  API Gateway        │────▶│  Lambda Router      │────▶│  Token Optimizer    │
└─────────────────────┘     └─────────────────────┘     └─────────────────────┘
                                      │                           │
                                      ▼                           ▼
┌─────────────────────┐     ┌─────────────────────┐     ┌─────────────────────┐
│  Semantic Cache     │◀───▶│  Model Selector     │◀───▶│  CloudWatch         │
│  (DynamoDB)         │     │  (Lambda)           │     │  Metrics            │
└─────────────────────┘     └─────────────────────┘     └─────────────────────┘
                                      │
                      ┌───────────────┼───────────────┐
                      ▼               ▼               ▼
         ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
         │ Small Model     │ │ Medium Model    │ │ Large Model     │
         │ (Claude Haiku)  │ │ (Claude Sonnet) │ │ (Claude Opus)   │
         └─────────────────┘ └─────────────────┘ └─────────────────┘


## Tech Stack
- Amazon Bedrock
- AWS Lambda
- API Gateway
- DynamoDB
- CloudWatch

## Possible Results (Expected)
- ~25–35% token reduction
- Lower model cost via intelligent routing
- Improved latency using caching

## How to Run
- Configure AWS credentials
- Deploy Lambda
- Invoke API Gateway endpoint
