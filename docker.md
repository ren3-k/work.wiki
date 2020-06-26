## CentOS 

FROM centos:7

RUN yum update -y && yum install -y \
docbook-dtds \
docbook-style-dsssl \
docbook-style-xsl \
gcc \
gettext \
git \
jade \
libxml2-devel \
libxslt \
libxslt-devel \
make \
readline-devel \


git clone https://github.com/pgsql-jp/jpug-doc.git

cd jpug-doc/

| URL | http://jpug-doc-web:1080/ |
| クロール対象とするURL | http://jpug-doc-web:1080/.* |
| 間隔 | 10 ミリ秒 |


