# ALB does not redirect HTTP requests into HTTPS ones misconfiguration detected in code
RuleID: APPSEC2_AWS_20
Sev: LOW
Cat: Public Exposure
Subcat: Load Balancing
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec2-aws-20

## Impact

Ensure that the behaviour of the Load balancer is redirect any traffic from the encrypted endpoint rather than handling on http or failing to respond.

## How to Fix

Resource: aws_lb, aws_lb_listener Arguments: redirect of aws_lb_listener { " resource "aws_lb" "lb_good" { } resource "aws_lb_listener" "listener_good" { load_balancer_arn = aws_lb.lb_good.arn port = "80" protocol = "HTTP" default_action { type = "redirect" redirect { port = "443" protocol = "HTTPS" status_code = "HTTP_301" } } } ", }
