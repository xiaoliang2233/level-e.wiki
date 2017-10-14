```typescript
/**
 * 把对象转换成Map类型的并返回
 * 
 * @param obj 任意对象
 */
export function obj2Map(obj: any): Map<string, any> {
  let strMap = new Map<string, any>();
  for (let k of Object.keys(obj)) {
    /** 让所有的key都变成字符串 */
    let key = `${k}`.trim();
    strMap.set(key, obj[k]);
  }
  return strMap;
}
/**
 * 状态管理器接口
 */
interface StatusManagementInterface {
  /**存放 */
  set(statusKey: string, value: Map<string, any>): boolean;
  /**是否存在 */
  has(statusKey: string): boolean;
  /**读取 */
  get(statusKey: string, kay: string): any
}

/**
 * 状态管理器
 * 
 */
class StatusManagement implements StatusManagementInterface {

  private statusMap: Map<string, Map<string, any>> = new Map();

  set(statusKey, value) {
    if (this.statusMap.has(statusKey)) return false;
    this.statusMap.set(statusKey, value);
    return true
  }

  has(statusKey) {
    return this.statusMap.has(statusKey);
  }

  get(statusKey, key) {
    let value: any | null = null;
    if (this.has(statusKey)) {
      let map = this.statusMap.get(statusKey);
      if (map.has(key)) {
        value = map.get(key);
      }
    }
    return value;
  }
}

export const statusManagement = new StatusManagement();
```
###储存状态

```typescript
/**
 * 
 * 
 * 机票相关的状态
 * 
 * 
 */

import { statusManagement, obj2Map } from './util';

/**
 * 机票相关的状态前缀名
 */
const $prefix = 'AIR-TICKET-'


// 订单状态
const _orderStatus: any = {
  '1': '待付款', '2': '出票中', '3': '已出票', '4': '已取消', '5': '退票处理中',
  '6': '部分退票完成', '7': '退票完成', '8': '已出票', '9': '已出票', '10': '已出票', '11': '已出票',
  '12': '退款处理中', '13': '退款中', '14': '拒绝退款', '15': '正在处理中', '16': '支付中', '17': '退款中',
  '18': '退款完成', '19': '退款失败', '20': '部分退款成功', '22': '部分退票处理中', '23': '部分退款中'
};
//51订单状态
const _orderStatus51: any = { 0: '已取消', 1: '处理中', 2: '待付款', 3: '出票中', 4: '已出票', 5: '部分退票', 6: '已退票', 7: '支付中', 8: '支付失败' }

const _ticketTypes: any = {
  '1': '国内机票', '2': '国内机票', '3': '国际机票', '4': "国际机票"
};

const _flightTypes: any = {
  '1': '单程', '2': '往返', '3': "单程", '4': "往返"
};

const _seatType: any = {
  '1': '经济舱',
  '2': '商务舱',
  '3': '头等舱',
  '4': '舒适A舱',
  '5': '超级经济舱',
  '6': '高端经济舱',
  '7': '尊享经济舱',
  '8': '超值经济舱',
  '9': '超值公务舱',
  '10': '超值头等舱',
  '11': '舒适经济舱',
  '12': '优惠商务舱',
  '13': '明珠经济舱',
  '14': '超值商务舱'
}

export const orderStatus_51 = obj2Map(_orderStatus51);
export const orderStatus = obj2Map(_orderStatus);
export const ticketTypes = obj2Map(_ticketTypes);
export const flightTypes = obj2Map(_flightTypes);
export const seatType = obj2Map(_seatType);

export const AIR_TICKET_ORDERSTATUS = `${$prefix}orderStatus`
export const AIR_TICKET_ORDERSTATUS_51 = `${$prefix}orderStatus_51`
export const AIR_TICKET_TICKETTYPES = `${$prefix}ticketTypes`
export const AIR_TICKET_FLIGHTTYPES = `${$prefix}flightTypes`
export const AIR_TICKET_SEATTYPE = `${$prefix}seatType`

statusManagement.set(AIR_TICKET_ORDERSTATUS_51, orderStatus_51);
statusManagement.set(AIR_TICKET_ORDERSTATUS, orderStatus);
statusManagement.set(AIR_TICKET_TICKETTYPES, ticketTypes);
statusManagement.set(AIR_TICKET_FLIGHTTYPES, flightTypes);
statusManagement.set(AIR_TICKET_SEATTYPE, seatType);
```
### 转换管道
把小东西整成一个module, 被shared Module引入并导出就可以了
```typescript


@Pipe({
  name: 'statusPipe'
})
export class statusPipe implements PipeTransform {
  transform(value: any, statusKey: string) {
    let v = `${value}`.trim();
    return statusManagement.get(statusKey, v);
  }
}

@NgModule({
  declarations: [statusPipe],
  exports: [statusPipe]
})
export class StatusManagementModule { }

```