1. About Vasyworks
Vasyworks is the collective name for a suite of systems used in the rental property management industry to register and publish vacancy information. It is primarily intended for rental property managers (both corporate and individual) to publish vacancy information for their managed properties to rental brokerage agencies.

Vasyworks consists of multiple projects, including VasyworksDB (database setup project), VasyworksMGR (vacancy data management project), VasyworksLIST (vacancy listing project), VasyworksAPI (vacancy API project), and VasyworksSEARCH (vacancy search project).

For a general overview of Vasyworks, please refer to the following website:

--
Vasyworks: Free Open-Source Rental Vacancy Information System [For Rental Property Managers]
https://vasyworks.yworks.net
--

A Docker test environment is also available for testing its operation:
https://github.com/y-yamamoto-yworks/Vasyworks-Docker

2. About VasyworksAPI (Vacancy API Project)
VasyworksAPI is a RESTful API project for publishing Vasyworks vacancy information to your own website or other platforms. It uses the database built with VasyworksDB and the vacancy data registered in VasyworksMGR. Using VasyworksAPI requires an API key from the company information registered in VasyworksMGR.

3. License for VasyworksAPI
The source code of this software is copyrighted by Yasuhiro Yamamoto and is available under the terms of the AGPLv3 (with an additional exception clause).

- Operation and direct modification by end users (no source code disclosure required):
  End users such as real estate management companies and self-managing property owners (whether individuals, corporations, or organizations) are exempt from the source code disclosure obligation under Section 13 of the AGPLv3 when they directly operate or modify this program themselves—without outsourcing to external parties—for their own business or activities, operating their own websites, or providing information or services to their own customers or users. You can use it with peace of mind.

- Modification and operation by contractors, system integrators, etc. under outsourcing agreements (source code disclosure required):
  When third parties—such as software development companies, contractors, system integrators (SIs), or freelancers—modify, build, or operate this program under contract or outsourcing from an end user (including contract work, outsourced services, setup assistance, feature additions, maintenance, etc.), the exception clause does not apply, and the source code disclosure obligation applies as stipulated by the AGPLv3.

- Providing this program itself as a managed service or SaaS (source code disclosure required):
  When providing or reselling this program itself (or substantially equivalent hosting, SaaS, PaaS, or managed services) as a service to third parties, the exception clause does not apply, and the source code disclosure obligation applies as stipulated by the AGPLv3.

* Note: In the cases above where the disclosure obligation applies, you must obtain a separate commercial license from the copyright holder to be exempt from the obligation to disclose the source code.

Please refer to the LICENSE file for details and official terms.

4. Operating Environment
The development environment is as follows:
- OS: Ubuntu 24.04
- Nginx 1.24.0
- PostgreSQL 16
- Python 3.12
- Django 5.2

5. Installation
Please refer to the following URL:
https://vasyworks.yworks.net/index.php/install/
