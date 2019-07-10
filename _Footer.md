tbl_cart, tbl_product, tbl_attach drop 후 다시 create.

create table tbl_product(
	product_id int not null auto_increment primary key,
	product_name varchar(30) not null,
	product_price int default 0 not null,
	product_desc varchar(300) not null
);

create table tbl_member2(
	userId varchar(10) not null primary key,
	userPw varchar(10) null,
	userName varchar(10) null,
	userRegdate timestamp NULL DEFAULT CURRENT_TIMESTAMP,
	userUpdatedate timestamp NULL DEFAULT NULL
);

create table tbl_cart (
	cartId int(11) not null auto_increment primary key,
	userId varchar(10) not null,
	product_id int(11) not null,
	amount int(11) default 0
);
제약조건
ALTER TABLE tbl_cart ADD CONSTRAINT cart_product_fk FOREIGN KEY(product_id)
REFERENCES tbl_product(product_id) ON DELETE CASCADE ON UPDATE CASCADE;
ALTER TABLE tbl_cart ADD CONSTRAINT tbl_cart_fk FOREIGN KEY(userId)
REFERENCES tbl_member2(userId) ON DELETE CASCADE ON UPDATE CASCADE;

create table tbl_attach(
	fullName varchar(150) not null,
	product_id int not null,
	regdate timestamp default CURRENT_TIMESTAMP,
	primary key(fullName)
);

alter table tbl_attach add constraint fk_product_attach
foreign key(product_id) references tbl_product(product_id);