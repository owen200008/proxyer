# Data Model

**Feature**: 前后端分离代理服务  
**Branch**: 001-go-vue-proxy-service  
**Date**: 2025-10-17

## Entities

### ProxyEndpoint
- Fields: name, address, port, status, updatedAt, note
- Validation: address 必须为有效主机或 URL；port 为有效端口范围；status ∈ {available, unavailable, unknown}

### UserSessionSelection
- Fields: sessionId, endpointRef, selectedAt, expiresAt
- Validation: sessionId 非空；endpointRef 指向有效端点；过期策略明确

### AccessPolicy
- Fields: allowedTargets, allowedPorts, purpose, effectiveAt
- Validation: 允许范围必须明确；拒绝超出范围的请求

## Relationships
- UserSessionSelection → ProxyEndpoint (many-to-one)
- AccessPolicy → ProxyEndpoint (one-to-many or global policy)

## State Transitions
- ProxyEndpoint.status: available → unavailable → available；触发列表状态刷新
- UserSessionSelection: 未选择 → 已选择；到期后需提示重新选择
