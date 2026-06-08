# Lab 1 — AWS Infrastructure

Triển khai hạ tầng AWS (VPC, EC2, Security Groups) qua **Terraform** hoặc **CloudFormation**.

---

## Terraform

### Yêu cầu
- Terraform >= 1.14.0
- AWS CLI đã cấu hình (`aws configure`)

### Chạy

```bash
cd terraform

# Khởi tạo
terraform init

# Xem trước thay đổi
terraform plan -var-file="terraform.tfvars"

# Triển khai
terraform apply -var-file="terraform.tfvars"

# Xóa hạ tầng
terraform destroy -var-file="terraform.tfvars"
```

---

## CloudFormation

### Yêu cầu
- AWS CLI đã cấu hình
- Có sẵn S3 bucket để chứa nested stack templates

### Chạy

```bash
cd cloudformation

# 1. Tạo S3 bucket
aws s3api create-bucket \
  --bucket lab-1-cfn-templates \
  --region ap-southeast-1 \
  --create-bucket-configuration LocationConstraint=ap-southeast-1

# 2. Upload templates
aws s3 cp . s3://lab-1-cfn-templates/cfn/ --recursive --exclude "*" --include "*.yaml"

# 3. Deploy
aws cloudformation deploy \
  --template-file main.yaml \
  --stack-name lab-1 \
  --region ap-southeast-1 \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
      ProjectName=lab-1 \
      TemplateBaseUrl=https://s3.amazonaws.com/lab-1-cfn-templates/cfn \
      KeyName=keypair-nt548 \
      AllowedSshCidr=<YOUR_IP>/32

# 4. Xóa hạ tầng
aws cloudformation delete-stack --stack-name lab-1 --region ap-southeast-1
aws s3 rm s3://lab-1-cfn-templates --recursive
aws s3api delete-bucket --bucket lab-1-cfn-templates --region ap-southeast-1
```

> Thay `<YOUR_IP>` bằng IP thực của bạn.