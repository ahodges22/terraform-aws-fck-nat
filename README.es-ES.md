

# Módulo de Terraform para fck-nat
Un módulo para desplegar una instancia NAT que ejecuta [fck-nat](https://github.com/AndrewGuenther/fck-nat) en una cuenta de AWS.

Advertencia: En general, deberías usar una pasarela NAT para entornos de producción. Este módulo ofrece una solución de muy bajo costo para fines de prueba y desarrollo.

## Ejemplo de uso

```
module "nat-instance" {
  source                      = "ahodges22/terraform-aws-fck-nat"
  name                        = "dev"
  vpc_id                      = "vpc-xxxx"
  public_subnet               = "subnet-xxxx"
  private_subnets_cidr_blocks = ["10.10.1.1/24"]
  private_route_table_ids     = ["rtb-xxxx"]
}
```

<!-- BEGIN_TF_DOCS -->
## Proveedores

| Nombre | Versión |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | 4.48.0 |

## Módulos

No hay módulos.

## Recursos

| Nombre | Tipo |
|------|------|
| [aws_instance.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance) | recurso |
| [aws_launch_template.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/launch_template) | recurso |
| [aws_route.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route) | recurso |
| [aws_security_group.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group) | recurso |
| [aws_security_group_rule.egress](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | recurso |
| [aws_security_group_rule.ingress_any](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group_rule) | recurso |
| [aws_ami.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/ami) | fuente de datos |
| [aws_ec2_instance_type.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/ec2_instance_type) | fuente de datos |

## Entradas

| Nombre | Descripción | Tipo | Predeterminado | Requerido |
|------|-------------|------|---------|:--------:|
| <a name="input_enable_monitoring"></a> [enable\_monitoring](#input\_enable\_monitoring) | Habilita la monitorización en la instancia NAT. | `bool` | `false` | no |
| <a name="input_enabled"></a> [enabled](#input\_enabled) | Habilita la instancia fck-nat. | `bool` | `true` | no |
| <a name="input_image_id"></a> [image\_id](#input\_image\_id) | Para una AMI proporcionada por el usuario. Por defecto, usa la última AMI de fck-nat. | `string` | `""` | no |
| <a name="input_instance_type"></a> [instance\_type](#input\_instance\_type) | El tipo de instancia para el NAT, se admite arm64. | `string` | `"t4g.nano"` | no |
| <a name="input_key_name"></a> [key\_name](#input\_key\_name) | Nombre del par de claves para la instancia NAT. | `string` | `""` | no |
| <a name="input_name"></a> [name](#input\_name) | El nombre a usar para los recursos asociados. | `string` | n/a | sí |
| <a name="input_private_route_table_ids"></a> [private\_route\_table\_ids](#input\_private\_route\_table\_ids) | Lista de IDs de las tablas de rutas de las subredes privadas. Se usa para configurar la ruta para que las subredes privadas utilicen la instancia NAT. | `list(string)` | `[]` | no |
| <a name="input_private_subnets_cidr_blocks"></a> [private\_subnets\_cidr\_blocks](#input\_private\_subnets\_cidr\_blocks) | Lista de bloques CIDR de las subredes privadas. La instancia NAT acepta conexiones desde estos CIDRs. | `list(string)` | n/a | sí |
| <a name="input_public_subnet"></a> [public\_subnet](#input\_public\_subnet) | El ID de la subred donde se colocará la instancia NAT. | `string` | n/a | sí |
| <a name="input_tags"></a> [tags](#input\_tags) | Etiquetas aplicadas a los recursos creados con este módulo | `map(string)` | `{}` | no |
| <a name="input_vpc_id"></a> [vpc\_id](#input\_vpc\_id) | El ID de la VPC. | `string` | n/a | sí |

## Salidas

| Nombre | Descripción |
|------|-------------|
| <a name="output_instance_id"></a> [instance\_id](#output\_instance\_id) | ID del grupo de seguridad de la instancia NAT |
| <a name="output_private_ip"></a> [private\_ip](#output\_private\_ip) | IP privada de la ENI para la instancia NAT |
<!-- END_TF_DOCS -->
