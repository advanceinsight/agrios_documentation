
Cloudpepper Hosting
===================

.. image:: img/cloudpepper.png
   :alt: Cloudpepper
   :width: 250px
   :align: right
   :target: https://cloudpepper.io/

`Cloudpepper <https://cloudpepper.io/>`_ is the recommended hosting partner for AgriOS, offering managed Odoo hosting optimized for production workloads.

Overview
--------

Cloudpepper provides:

- Managed Odoo hosting with automatic updates
- High availability and scalability
- Automated backups and disaster recovery
- SSL certificates and security hardening
- Technical support for hosting-related issues

Getting Started with Cloudpepper
--------------------------------

1. Create a Cloudpepper Account
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Visit `cloudpepper.io <https://cloudpepper.io/>`_
2. Sign up for an account or contact sales for enterprise plans
3. Choose a hosting plan that fits your requirements

2. Request an AgriOS Instance
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Contact Cloudpepper support or Advance Insight to set up an AgriOS instance:

- Specify Odoo 18 for AgriOS 1.0.0
- Request the AgriOS module set to be pre-installed
- Provide your organization details for initial configuration

3. Access Your Instance
^^^^^^^^^^^^^^^^^^^^^^^

Once provisioned, you will receive:

- Instance URL (e.g., ``https://yourorg.cloudpepper.io``)
- Administrator credentials
- Access to the Cloudpepper management portal

Initial Configuration
---------------------

After accessing your AgriOS instance:

1. **Change default passwords**: Update the admin password immediately
2. **Configure company settings**: Set up your organization details
3. **Install required modules**: Activate the AgriOS modules you need
4. **Set up users**: Create accounts for your team members
5. **Configure areas and groups**: Set up your geographic hierarchy and farmer groups

Managing Your Instance
----------------------

Cloudpepper Portal
^^^^^^^^^^^^^^^^^^

The Cloudpepper management portal allows you to:

- Monitor instance health and performance
- View and restore backups
- Access logs for troubleshooting
- Request support tickets

Backups
^^^^^^^

Cloudpepper performs automatic daily backups. To request a manual backup or restore:

1. Log into the Cloudpepper portal
2. Navigate to your instance settings
3. Use the backup/restore options

Updates
^^^^^^^

Cloudpepper manages Odoo core updates. For AgriOS module updates:

1. Contact Advance Insight or your implementation partner
2. Schedule update during a maintenance window
3. Test in a staging environment before production (recommended)

Integrations
------------

API Access
^^^^^^^^^^

Your Cloudpepper instance supports standard Odoo API access:

- XML-RPC and JSON-RPC APIs
- REST API (if configured)
- Webhook integrations

To enable API access, contact Cloudpepper support to ensure appropriate firewall rules are in place.

External Services
^^^^^^^^^^^^^^^^^

Connecting to external services (e.g., KoBoToolbox, payment gateways):

1. Ensure outbound connections are allowed
2. Configure API credentials in AgriOS settings
3. Test connectivity before going live

Support
-------

For hosting-related issues:

- **Cloudpepper Support**: Contact through the Cloudpepper portal
- **AgriOS Application Support**: Contact Advance Insight

For more information about Cloudpepper services, visit `cloudpepper.io <https://cloudpepper.io/>`_.
