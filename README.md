export default function merge(...dicts) {
    const result = {};
    dicts.forEach((dict) => {
        Object.entries(dict).forEach(([key, value]) => {
            if (!result[key]) {
                result[key] = [];
            }
            if (!result[key].includes(value)) {
                result[key].push(value);
            }
        });
    });
    return result;
}
