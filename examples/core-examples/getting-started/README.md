# 01 — Getting Started

A minimal Spring Boot application embedding the Operaton engine, demonstrating
the three building blocks of every process application: a **service task**
backed by a Java delegate, a **user task** with a candidate group, and an
**exclusive gateway** routing on a process variable.

## What you will learn

- Embed Operaton in Spring Boot with the new ("Neo") web apps via
  `operaton-bpm-spring-boot-starter-webapp-neo`
- Implement a `JavaDelegate` as a Spring bean and wire it with
  `operaton:delegateExpression`
- Route with an exclusive gateway, condition expressions, and a default flow
- Assign user tasks to a group with `operaton:candidateGroups` and give them a
  generated form
- Verify a process end-to-end with Testcontainers (real PostgreSQL)

## Process model


![Order Approval Process](src/main/resources/order-approval.png)

## Prerequisites

- JDK 21
- Docker (for PostgreSQL — both for local runs and the integration tests)

## Run it

```bash
# Make wrappers executable on macOS/Linux
chmod +x mvnw gradlew

docker compose up -d --wait
./mvnw spring-boot:run      # or: ./gradlew bootRun
```

Open http://localhost:8080 — the Operaton web apps (Neo), login `demo` / `demo`.

## Walk through it

1. Start an instance needing approval:
   ```bash
   curl -u demo:demo -H 'Content-Type: application/json' \
     -d '{"variables":{"quantity":{"value":3,"type":"Integer"},"unitPrice":{"value":500.0,"type":"Double"}}}' \
     http://localhost:8080/engine-rest/process-definition/key/order-approval/start
   ```
2. Open **Tasks** and select **Approve order**. Click the *Assignee* field and
   choose **Claim**, tick **Approve this order**, then click **Complete Task**.
3. Open **Processes**, switch on **Enable History Mode** and open
   *Order Approval* — the finished instance ended in *Order approved*.
4. Repeat with `"quantity":{"value":1}` — total 500 skips approval and the
   instance completes immediately (visible only in history mode).

## How it works

- [order-approval.bpmn](src/main/resources/order-approval.bpmn) is
  auto-deployed from the classpath at startup.
- [CalculateOrderTotalDelegate](src/main/java/org/operaton/examples/gettingstarted/CalculateOrderTotalDelegate.java)
  is a Spring `@Component`; the service task references it by bean name via
  `operaton:delegateExpression="${calculateOrderTotalDelegate}"`.
- The first gateway's outgoing flow `total ≥ 1000` carries
  `${orderTotal >= 1000}`; the auto-approve flow is that gateway's default.
- The second gateway routes on `${approved}`; its default flow is the
  rejection path, so an order is only approved on an explicit `approved=true`.
- *Approve order* declares a generated form (`operaton:formField` `approved`,
  type boolean), which the web apps render as the checkbox.
- The web apps are switched on with `operaton.bpm.webapp.neo.enabled: true` in
  [application.yaml](src/main/resources/application.yaml) and served at the
  application root.

## Run the tests

```bash
./mvnw verify        # or: ./gradlew build
```

[OrderApprovalProcessIT](src/test/java/org/operaton/examples/gettingstarted/OrderApprovalProcessIT.java)
boots the application against a Testcontainers PostgreSQL, drives all three
paths end-to-end (auto-approval, manual approval, rejection), and checks that
the web apps are served at the root.
