Welcome to the qh wiki!

20230702 修改数据库

```
ALTER TABLE `qh`.`qh_goods` 
ADD COLUMN `availability` TINYINT(4) NOT NULL DEFAULT 0 COMMENT '0-默认，1-RTS，2-Similar， 3-WFP' AFTER `status`;

ALTER TABLE `qh`.`qh_goods` 
ADD COLUMN `processing_time` VARCHAR(45) NOT NULL AFTER `availability`;
```
