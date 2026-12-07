# Illuin

**Illuin** is the code name for an optional, premium web interface for the **Enterprise Cloud Platform (ECP)**.

## The idea

The Enterprise Cloud Platform is a multi-repository, fully DevOps-driven platform. Its Terraform and Terragrunt code is deployed through each customer's own Azure DevOps environment.

Illuin adds a web layer on top of that foundation to give deeper insight into the platform:

- **Platform insights:** a consolidated view of what the platform has deployed and its current state
- **Azure insights:** relevant signals from the customer's Azure environment, all in one place
- **Azure Policy conflicts:** find and explain policy conflicts before they block deployments
- **Premium features:** more capabilities offered to customers on top of the core platform

## Design principle: plug in, plug out

Illuin only observes and adds to the platform. It never runs it.

- All platform logic stays with each customer and runs in their own Azure DevOps environment.
- Illuin is optional. If it is switched off or removed, the platform keeps running exactly as before.
- Nothing in the core platform may depend on Illuin.

## The name

In Tolkien's *Silmarillion*, **Illuin** is one of the Two Lamps of the Valar. Before the Sun and Moon existed, it stood on a great pillar in the north of Middle-earth and lit the world from above. This project aims to do the same for the platform: shed light on it from above, without becoming part of the ground it illuminates.

## Status

Early concept and development.
