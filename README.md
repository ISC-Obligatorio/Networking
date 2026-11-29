# Networking
<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

| Name | Version |
| ---- | ------- |
| <a name="provider_aws"></a> [aws](#provider\_aws) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
| ---- | ---- |
| [aws_internet_gateway.igateway](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/internet_gateway) | resource |
| [aws_route_table.rt-privada-rds](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table) | resource |
| [aws_route_table.rt-publica](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table) | resource |
| [aws_route_table_association.rt-privada-rds-1](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table_association) | resource |
| [aws_route_table_association.rt-privada-rds-2](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table_association) | resource |
| [aws_route_table_association.rt-publica-1](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table_association) | resource |
| [aws_route_table_association.rt-publica-2](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table_association) | resource |
| [aws_subnet.subnet-privada-rds-1](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/subnet) | resource |
| [aws_subnet.subnet-privada-rds-2](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/subnet) | resource |
| [aws_subnet.subnet-publica-1](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/subnet) | resource |
| [aws_subnet.subnet-publica-2](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/subnet) | resource |
| [aws_vpc.vpc-e-commerce](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc) | resource |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_availability-zone-az1"></a> [availability-zone-az1](#input\_availability-zone-az1) | n/a | `any` | n/a | yes |
| <a name="input_availability-zone-az2"></a> [availability-zone-az2](#input\_availability-zone-az2) | n/a | `any` | n/a | yes |
| <a name="input_subnet-privada-rds-1"></a> [subnet-privada-rds-1](#input\_subnet-privada-rds-1) | n/a | `any` | n/a | yes |
| <a name="input_subnet-privada-rds-2"></a> [subnet-privada-rds-2](#input\_subnet-privada-rds-2) | n/a | `any` | n/a | yes |
| <a name="input_subnet-publica-1"></a> [subnet-publica-1](#input\_subnet-publica-1) | n/a | `any` | n/a | yes |
| <a name="input_subnet-publica-2"></a> [subnet-publica-2](#input\_subnet-publica-2) | n/a | `any` | n/a | yes |
| <a name="input_vpc_cidr"></a> [vpc\_cidr](#input\_vpc\_cidr) | n/a | `any` | n/a | yes |

## Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_lb_subnet_publica_1_id"></a> [lb\_subnet\_publica\_1\_id](#output\_lb\_subnet\_publica\_1\_id) | n/a |
| <a name="output_lb_subnet_publica_2_id"></a> [lb\_subnet\_publica\_2\_id](#output\_lb\_subnet\_publica\_2\_id) | n/a |
| <a name="output_subnet_privada_rds_1_id"></a> [subnet\_privada\_rds\_1\_id](#output\_subnet\_privada\_rds\_1\_id) | n/a |
| <a name="output_subnet_privada_rds_2_id"></a> [subnet\_privada\_rds\_2\_id](#output\_subnet\_privada\_rds\_2\_id) | n/a |
| <a name="output_vpc_id"></a> [vpc\_id](#output\_vpc\_id) | n/a |
<!-- END_TF_DOCS -->