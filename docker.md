## CentOS 

FROM centos:7

RUN yum update -y && yum install -y \
jade \
libxslt \
docbook-dtds \
docbook-style-xsl \
docbook-style-dsssl \
libxml2-devel \
libxslt-devel \
git
