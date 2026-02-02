# Introducing Google Cloud

## [Cloud computing overview](https://youtu.be/ph5hjgOAf40)

**Cloud computing:** Es una manera de usar tecnologias de la informacion (IT), con estas 5 caracteristicas importantes:

1. El cliente tiene **acceso a recursos de computo bajo demanda**
2. El cliente tiene **acceso a estos recursos a traves de internet**, desde cualquier parte
3. El proveedor de estos recursos los asigna a los usuarios fuera de este grupo
4. **Los recursos son elasticos**, por lo tanto flexibles.
5. Los clientes **solo pagan lo que usan** o reservan a medida que avanzan.

### ¿por qué es tan atractivo el modelo de la nube hoy en día?

1. Primera ola: colocation
2. Segunda ola: virtualized data center
3. Tercera ola: arquitectura basada en contenedores

## [IaaS and PaaS](https://youtu.be/C7cb6kFhNmw)

IaaS = Infrastructure as a Service

PaaS = Platform as a Service

### IaaS

Offerings provide 

- raw compute
- storage
- network capabilities
  
Organized virtually into resources that are similar to physical data centers.

Compute Engine is an example of a Google Cloud IaaS service.

### PaaS

Offerings, in contrast, bind code to libraries that provide access to the infrastructure application needs. This allows more resources to be focused on application logic.

App Engine is an example of a Google Cloud PaaS service.

### Model

    In the IaaS model, pay for the resources they allocate<br>
    in the PaaS model, pay for the resources they use.

As cloud computing has evolved, the momentum has shifted toward **managed infrastructure** and **managed services.**

Serverless is yet another step in the evolution of cloud computing.
    - Cloud Run
    - Cloud Run functions


## [The Google Cloud network](https://youtu.be/DJGdIDTGTwI)

Google Cloud corre en su propia red global, sobre la cual a invertido billones durante los años.

**Latency** measures the time a packet of information takes to travel from its source to its destination.

Locations -> Regions -> Zones

**Regions** represent independent geographic areas and are composed of zones.

A **zone** is an area where Google Cloud resources are deployed.

You can run also resources in different regions.

Some of Google Cloud’s services support placing resources in what we call a **multi-region**.

## [Environmental impact](https://youtu.be/yOoOz6umhz0)

Altogether, existing data centers **use roughly 2% of the world’s electricity.**

With this in mind, Google works to make their data centers run as efficiently as possible.

_Google's data centers were the first to achieve **ISO 14001 certification**_, which is a standard that maps out a framework for an organization to enhance its environmental performance through improving resource efficiency and reducing waste.

- founding decade, Google became the first major company to be **carbon neutral**.
- second decade, we were the first company to achieve 100% **renewable energy**.
- By 2030, we aim to be the first major company to operate **completely carbon free**.

## [Security](https://youtu.be/BggWZl8qTzk)

Google Infrastructure Security layers:

- Hardware infrastructure layer
- Service deployment layer
- User Identity layer
- Storage Services layer
- Internet Communication layer
- Operational Security layer

## [Open source ecosystems](https://youtu.be/gYZGSrNffF8)

Google publishes key elements of technology using open source licenses to create ecosystems that provide customers with options other than Google.

- **TensorFlow**, an open source software library for machine learning developed inside Google, is at the heart of a strong open source ecosystem.
- **Kubernetes** and **Google Kubernetes Engine** give customers the ability to mix and match microservices running across different clouds
- **Google Cloud Observability** lets customers monitor workloads across multiple cloud providers.

## [Pricing and billing](https://youtu.be/PRRf8y-Y5Bo)

Visit cloud.google.com/products/calculator to try it out.

Google was the first major cloud provider to deliver **per-second billing** for its infrastructure-as-a-service compute offering, Compute Engine.

Para evitar sobre costos, Google Cloud Ofrece:

- Budgets
- Alerts
- Reports
- Quotas
  - Rate Quota, reset after specific time
  - Allocation Quota, Governs number of resources
