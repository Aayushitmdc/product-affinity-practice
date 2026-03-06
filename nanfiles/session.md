# Source-Aligned & Consumer-Aligned Data Product Training

**Speaker:** Nanda Page  
**Audience:** Lenovo China Team (150+ Developers)  
**Duration:** 50 Minutes  

---

## SECTION 1: Opening & Introduction (0:00 – 2:00)

Hello everyone, and welcome!  
I’m Nanda Page. Thank you all for joining today’s session.

We have more than 150 developers from the Lenovo China team here, and I’m really excited to walk you through how we build **data products on DataOS**, end to end.

Today, we’ll focus on **two types of data products**:
- **Source-Aligned Data Products**
- **Consumer-Aligned Data Products**

Let me quickly explain what each one is and how they work together.

Source-Aligned Data Products form the **foundation layer**.  
They sit close to the source systems. Their main responsibility is to **clean, validate, and govern raw data**. This is where we ensure data quality, lineage, and trust. Once built, these products are stable and reusable by multiple teams across the organization.

Consumer-Aligned Data Products are **outcome-driven**.  
Here, instead of starting from raw data, we start from a **business question or use case**. We focus on building a **semantic model** that makes data easy to understand and easy to use for business teams.

The key idea to remember is this:  
**Source-Aligned feeds Consumer-Aligned.**

Clean, governed data flows into meaningful business insights.  
That’s the full journey we’re going to build together today.

**[SHOW ON SCREEN: Architecture diagram]**

Let me walk you through this diagram.

On the far left, we start with our **source systems**, which in this session is Postgres.  
The first step is creating **Depots and Secrets**, which securely connect DataOS to our source systems.

Next, we use **Scanner and Metis** to scan and explore metadata.

Then we move into **data transformation and ingestion** using the **Flare stack**.

After that, we apply **data quality checks using Soda**, define **Service Level Objectives (SLOs)**, and set up **monitoring and alerts using Monitor and Pager**.

All of these components are bundled and registered as a **Source-Aligned Data Product** in the **Data Product Hub**.

On top of this foundation, we build a **semantic model using Lens**, which defines tables, metrics, and views. This gets bundled and registered as a **Consumer-Aligned Data Product**.

Finally, business teams can consume these data products using **BI tools, notebooks, or APIs**, without worrying about infrastructure or complex setup.

**[SHARE IN CHAT]**
- DataOS Documentation: https://dataos.info  
- Data Product Foundations: https://dataos.info/learn/about_dp_foundations_track/  
- Module 1: https://dataos.info/learn/dp_foundations1_learn_track/  
- Module 2: https://dataos.info/learn/dp_foundations2_learn_track/  

---

## SECTION 2: Session Structure & Use Case (2:00 – 5:00)

Here’s how today’s session is structured.

In the **first half**, we’ll build a **Source-Aligned Data Product**. This includes:
- Connecting to the source system
- Scanning metadata
- Applying data quality checks
- Transforming and ingesting data
- Deploying and registering the product

In the **second half**, we’ll build a **Consumer-Aligned Data Product** on top of it. This includes:
- Creating a semantic model
- Defining business-friendly views and metrics
- Registering everything in the Data Product Hub

Along the way, you’ll work with several **DataOS resources**, such as:
- Secrets
- Depots
- Workflows
- Bundles

You’ll also see different **DataOS stacks** in action:
- **Flare** for batch processing and transformations
- **Scanner** for metadata extraction
- **Soda** for data quality testing

Now let’s talk about the use case.

We’re building a **Product Affinity Data Product**.  
It identifies cross-sell opportunities by analyzing products that are frequently purchased together.

We’ll use three datasets from Postgres:
- Customer data
- Product data
- Purchase data

The output of this data product helps power smarter recommendations and supports better sales decisions. Once published, teams can explore this data in BI tools, analyze it in notebooks, or connect to it using APIs.

**[SHOW ON SCREEN: Source-Aligned and Consumer-Aligned outputs side by side]**

For the Source-Aligned Data Product, our steps are:
1. Connect to source systems  
2. Scan metadata  
3. Apply quality checks  
4. Transform and ingest data  
5. Observe and monitor  
6. Deploy and register the product  

---

## SECTION 3: Prerequisites (5:00 – 10:00)

Before we start building, let’s make sure everyone has the prerequisites in place.

You need three things:
1. Access to your **DataOS context**
2. The **dataos-ctl CLI** installed
3. **Visual Studio Code** as your editor

**[SHARE IN CHAT]**
- CLI Installation: https://dataos.info/interfaces/cli/installation/  
- VS Code: https://code.visualstudio.com/download  

To initialize the CLI, run:

```bash
dataos-ctl init
```

When the CLI asks whether you are an operator, select **“N”**.

Operators manage infrastructure and will see additional setup steps.  
Since we’re working as **data product developers**, we don’t need those steps.

Next, log in:

```bash
dataos-ctl login
```
After logging in, verify your permissions:

```bash
dataos-ctl user get
```

You can also confirm your roles and tags from the DataOS profile page.

## SECTION 4: Source-Aligned Data Product (10:00 – 35:00)
### **Step 1: Source Connection – Secrets & Depot (10:00 – 18:00)**

Every data product starts by connecting to source systems.
In DataOS, this is done using a Depot.

A Depot defines where the data lives and how DataOS connects to it.
However, we never hardcode credentials directly in the Depot YAML.

Instead, we create Instance Secrets separately and reference them from the Depot.
This is a security best practice.

For our Postgres source, we create two secrets:

- A read-only secret for scanning and querying

- A read-write secret for ingestion

[SHOW ON SCREEN: Instance Secret YAMLs]

Each secret includes:

- A name

- Version

- Type set to instance-secret

- Credentials under the data section

- An ACL value (r or rw) to control access

Apply the secrets:
```bash
dataos-ctl apply -f postgres-r.yaml
dataos-ctl apply -f postgres-rw.yaml
```

Next, create the Depot.

The Depot YAML references the secrets and defines JDBC connection details such as:

- Host

- Port

- Database name

- Subprotocol

[SHOW ON SCREEN: Depot YAML]

Apply the Depot:
```bash
dataos-ctl apply -f depot.yaml
```

After applying, open the **Operations** app and verify the Depot status.
If the status is active, the connection is working.

[SHARE IN CHAT]
Depot Docs: https://dataos.info/resources/depot/

### Step 2: Metadata Scanning & Exploration (18:00 – 22:00)

Once the Depot is active, we scan metadata using **Scanner**.

Scanner crawls the source and registers schemas, tables, and columns in **Metis**, which is DataOS’s metadata catalog.

We create a simple Scanner workflow that points to our Postgres Depot.

**[SHOW ON SCREEN: Scanner workflow YAML]**

Apply it:

```bash
dataos-ctl apply -f scanner-workflow.yaml
```


After the workflow completes, open Workbench.
Select the cluster, choose your catalog and schema, and run SQL queries to explore the data.

[SHARE IN CHAT]
**Workbench: https://dataos.info/interfaces/workbench/**

### Step 3: Data Quality & SLOs (22:00 – 26:00)

Data quality is a core part of building **trustworthy data products**.

In DataOS, we define **Service Level Objectives (SLOs)** using the **Soda stack**.

For our use case, we define checks across six dimensions:

- Schema  
- Accuracy  
- Completeness  
- Validity  
- Uniqueness  
- Freshness  

For example:
- Customer ID should not be null  
- Customer ID should be unique  
- Data should not be older than seven days  

**[SHOW ON SCREEN: Soda quality YAMLs]**

Apply the workflows:
```bash
dataos-ctl apply -f customer-quality.yaml
dataos-ctl apply -f product-quality.yaml
```

After execution, results are visible in Metis, showing which checks passed and which failed.

### Step 4: Data Transformation & Ingestion (26:00 – 32:00)

Once data passes quality checks, we move to transformation and ingestion.

First, create a workspace.  
A workspace is an isolated environment where your resources run.

dataos-ctl workspace create -n <workspacename>

We use **Flare**, the batch processing stack in DataOS.

We have two Flare workflows:

- One generates the **Product Affinity Matrix**  
- The other generates **Cross-Sell Recommendations**  

Both workflows:
- Read data from Postgres  
- Apply SQL transformations  
- Write outputs to the Lakehouse in **Iceberg format**  

**[SHOW ON SCREEN: Flare workflow YAMLs]**

Deploy the workflows:

dataos-ctl apply -f wf-affinity-matrix.yaml -w <workspace>  
dataos-ctl apply -f wf-cross-sell.yaml -w <workspace>  

Monitor execution in the **Operations app**.  
Once completed, verify the output tables in **Workbench**.

---

### Step 5: Deploy & Register the Source-Aligned Data Product (32:00 – 35:00)

Now we package everything as a **Source-Aligned Data Product**.

This involves:
- A **Bundle** to group related resources  
- A **Data Product Specification**  
- A **Scanner workflow** to register the product  

**[SHOW ON SCREEN: Bundle YAML]**

dataos-ctl apply -f bundle.yaml

**[SHOW ON SCREEN: Data Product Spec YAML]**

dataos-ctl product apply -f productaffinity.yaml

Finally, register the product:

dataos-ctl apply -f scanner.yaml

Verify the registration:

dataos-ctl product get

Your **Source-Aligned Data Product** should now be active and visible in the **Data Product Hub**.

---

## SECTION 5: Consumer-Aligned Data Product (35:00 – 48:00)

Now we move to the **Consumer-Aligned layer**, which is built on top of the Source-Aligned product.

The key component here is the **Semantic Model**, built using **Lens**.

---

### Repository Setup & Semantic Model (35:00 – 45:00)

We organize our semantic model code in a **Git repository**.

The repository includes:
- SQL files  
- Table definitions  
- View definitions  
- User group definitions  

Lens models define:
- Dimensions  
- Measures  
- Joins  
- Business-friendly views  
- Row-level access control  

For example:
- Customer risk segments  
- Cross-sell opportunity scores  
- Purchase frequency and total spend  

**[SHOW ON SCREEN: SQL, Table, View, and User Group files]**

User Groups control access.  
Different teams can see different data based on roles and regions.

---

### Deploy & Register the Consumer-Aligned Data Product (46:00 – 48:00)

Deploy the Lens model using a **Lens deployment YAML**.

**[SHOW ON SCREEN: Lens deployment YAML]**

Make sure the repository credentials and paths are correct.

Then package and register the Consumer-Aligned product, just like before:

dataos-ctl apply -f bundle.yaml  
dataos-ctl product apply -f productaffinity.yaml  
dataos-ctl apply -f scanner.yaml  

Verify:

dataos-ctl product get

Your **Consumer-Aligned Data Product** should now be live and searchable.

---

## SECTION 6: Wrap-Up & Closing (48:00 – 50:00)

Let’s quickly recap what we accomplished today.

We:
- Connected securely to Postgres  
- Scanned metadata  
- Applied data quality checks  
- Transformed and ingested data using Flare  
- Built and registered a Source-Aligned Data Product  
- Built a semantic model using Lens  
- Registered a Consumer-Aligned Data Product  

Your data products are now live in the **Data Product Hub**.

Business teams can:
- Discover data products  
- Explore metrics and views  
- Run queries  
- Use BI tools  
- Connect via APIs  

All without needing to understand infrastructure.

Thank you all for joining today.  
I hope this session gave you a clear, hands-on understanding of how to build **Source-Aligned and Consumer-Aligned Data Products on DataOS**.
