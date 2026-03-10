# Lab 1: Cloud Storage

export BUCKET_NAME=sanket-capgemini

echo $BUCKET_NAME

gsutil ls gs://$BUCKET_NAME

gsutil cp a.txt gs://$BUCKET_NAME

gsutil acl get gs://$BUCKET_NAME/a.txt 
