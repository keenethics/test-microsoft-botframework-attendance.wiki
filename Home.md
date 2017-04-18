## db v.0.1

db.users

db.hollidays - info about unworked days

db.events - info about type of event user take (dayoff/sick leave etc.)
_______________________________________________________________________
db.hollidays: {
* year: number
* months [{
* * month: number
* * hollidays: [Date, Date,...]
* * totalWorkingDays: number} , {...}, {...}, ...}]
}
_______________________________________________________________________
db.events: {
* srartAt: Date
* endAt: Date
* user: string
* type: string
* comment: string
* responses: [{user: string, status: string}, ...]
* totalUnworkedDays: number
}
_______________________________________________________________________
db.users: {
* name: string
* role: string
* contact: Object
* usedVacation: number
* availableSickLeave/halfSickLeave: number
* workedInfo: [{
* * year: number
* * months [{
* * * month: number
* * * actualWorkedDays: number} , {...}, {...}, ...]
* * }, ...]
* events:[{db.Events.id, status}, {...}, {...}]
}