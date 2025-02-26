```mermaid
title: API Extensions
config:
  theme: 'base'
  handDrawnSeed: '137'
  deterministicIds: true
  securityLevel: "antiscript"
  darkMode: 'false'
  layout: elk
  fontSize: '35px'
  look: 'handDrawn'

  themeVariables:
    primaryColor: '#ff8228'
    secondaryColor: '#2a8efd'
    tertiaryColor: '#03c883'

    primaryTextColor: '#0d131c'
    secondaryTextColor: '#0d131c'
    tertiaryTextColor: '#0d131c'

    primaryBorderColor: '#7C0000'
    lineColor: '#ffc93f'

  fontFamily: "sans-serif"
  fontWeight: "bold"
  fontStyle: "oblique"
---
classDiagram
    title Kubernetes API Extensions
    accTitle: Kubernetes API Extensions
    accDescr: Describes the objects

    class Models {
        name
        namespace
        minReplicas
        maxReplicas
        resourceLimits
    }

    class Weights {
        name
        namespace
        url
        secretRef
    }

    class Environments {
        name
        namespace
        externalDnsServiceAccount
        googleProject
    }

    class EnvironmentBindings {
        name
        namespace
        modelRef
        weightsRef
        networkRef
    }

    class Meshes {
        name
        namespace
        externalDNS
        peerAuthentication
        publicGateway
        gatewayType
        environmentProfile
        certificateManagerIntegration
        endUserAuthorization
        certificateManagement
    }

    class IstioGateway
    class ExternalDNS
    class CertManager

    Models "1" o-- "1" Weights : references
    Meshes "1" o-- "many" Models : selects
    Meshes "1" --> "1" IstioGateway : serves (internal network or Internet network)

    %% Applying individual styling
    style Models stroke-width:4px,rx:10px
    style Weights stroke-width:4px,rx:10px
    style Environments stroke-width:4px,rx:10px
    style EnvironmentBindings stroke-width:4px,rx:10px
    style Meshes stroke-width:4px,rx:10px
    style IstioGateway stroke-width:4px,rx:10px
    style ExternalDNS stroke-width:4px,rx:10px
    style CertManager stroke-width:4px,rx:10px
~~~